# Deployment Guide

This guide shows how I deployed this project, and how you can repeat it on
your own cluster. Where I used my own account or values, a note tells you what
to change.

For an overview of the project, see [README.md](README.md).

## Contents

1. [Prerequisites](#prerequisites)
2. [Part 1: Jenkins setup](#part-1-jenkins-setup)
3. [Part 2: Argo CD RBAC (only for a custom namespace)](#part-2-argo-cd-rbac-only-for-a-custom-namespace)
4. [Part 3: Deployment steps](#part-3-deployment-steps)

## Prerequisites

This guide does not cover installing these tools. Have them ready before you
start:

- **Docker** on the machine where you build and push images.
- **Git** and a **GitHub account** with your own **public copy** of this repo.
  You must either fork it or import it as a new repository. You cannot
  deploy straight from my repo, because my images on GHCR are **private**, so
  the cluster can only pull them with my credentials. You push your own
  images to your own GHCR account instead. The repo name can be anything; I
  call it `<your-repo-name>` below. (Argo CD reads the repo without
  credentials, so a private repo needs repo credentials added in Argo CD.)
- **A Kubernetes cluster** with `kubectl` configured. Any cluster works (kind,
  Minikube, kubeadm, EKS, GKE, AKS). I used a local kind cluster.
- **Jenkins** with the Kubernetes plugin. In my setup the Jenkins controller
  runs on the host and the agent pods run on the kind cluster.
- **Argo CD** installed in the cluster, in any namespace. I used a custom
  namespace called `gitops`; the default is `argocd`.
- **Two GitHub personal access tokens:**
  - one with only `write:packages`, to push images to GHCR
  - one with only `read:packages`, for the cluster's image pull secret

## Part 1: Jenkins setup

I configured Jenkins in its UI and with `kubectl`, not in code, so none of
this is stored in the repo. The `Jenkinsfile` expects this setup, so create
the same values.

### 1.1 Create the ServiceAccount and RBAC

The Jenkins controller creates agent pods on demand, so its ServiceAccount
needs permission to manage pods. Run once, with `kubectl` pointed at your
cluster:

```bash
kubectl create serviceaccount jenkins-admin -n default

kubectl create clusterrolebinding jenkins-admin-binding \
  --clusterrole=cluster-admin \
  --serviceaccount=default:jenkins-admin
```

Verify:

```bash
kubectl get clusterrolebinding jenkins-admin-binding
kubectl auth can-i create pods -n default \
  --as=system:serviceaccount:default:jenkins-admin
# should print: yes
```

> **Note:** `cluster-admin` grants full access to the entire cluster. This is
> fine for a lab or learning setup. For production, create a restricted Role
> (pods, pods/exec, pods/log) and bind that instead.

### 1.2 Create a token and add it to Jenkins

A ServiceAccount has no usable token by default (Kubernetes 1.24+), so
generate one:

```bash
kubectl create token jenkins-admin -n default --duration=8760h
```

Copy the output. It expires after the duration you set (8760h = 1 year), so
repeat this and update the credential when it does. A one-year token is fine
for a homelab; use a shorter duration anywhere else.

In Jenkins: *Manage Jenkins -> Credentials -> System -> Global credentials ->
Add Credentials*. Choose kind **Secret text**, paste the token in *Secret*, and
set the ID to `happy` (any name works). Never commit this token.

### 1.3 Configure the Kubernetes cloud

How Jenkins connects to the kind cluster depends on **where Jenkins runs**.
Check this first, because it decides the *Kubernetes URL* and *Jenkins URL*
below.

**Case A: Jenkins runs on the host machine (outside Docker).** This is my
setup. The two do not need to share a Docker network. In *Manage Jenkins ->
Clouds -> Kubernetes*, enter the API server URL that kind exposes on the host
(find it with `kubectl cluster-info`, for example `https://127.0.0.1:<port>`)
and your credentials (the token from 1.2). The table below shows these values.

**Case B: Jenkins and the kind cluster both run in Docker containers.** I did
not test this setup myself; it follows standard Docker networking. They are in
different containers, so Jenkins cannot reach the cluster until both are on
the **same Docker network**. Connect the Jenkins container to the `kind`
network:

```bash
docker network connect kind <jenkins-container-name>

# Check that both containers are now on the kind network
docker network inspect kind
```

Then use addresses that work *inside* Docker, not `127.0.0.1`:

- **Kubernetes URL:** the kind control-plane container, for example
  `https://kind-control-plane:6443` (the name is `<cluster-name>-control-plane`;
  confirm it with `docker ps`), or its IP from `docker network inspect kind`.
- **Jenkins URL:** the Jenkins container on the same network, for example
  `http://<jenkins-container-name>:8080`, so the agent pods can reach it.

`127.0.0.1` does not work in Case B, because inside the Jenkins container it
points to the container itself, not to your cluster.

In both cases, finish the cloud settings with the credentials from 1.2.

*Manage Jenkins -> Clouds -> Kubernetes* (my values are for Case A):

| Setting | My value | Notes |
|---|---|---|
| Kubernetes URL | `https://127.0.0.1:<port>` | The kind API server port. Find it with `kubectl cluster-info`. It changes if you recreate the cluster. |
| Disable https certificate check | enabled | Local kind only. On a real cluster, paste the CA certificate instead. |
| Namespace | `default` | Agent pods are created here. |
| Credentials | the token credential (`happy`) | Use the one you created in 1.2. |
| WebSocket | enabled | Agents connect over the normal Jenkins port, so port 50000 is not needed. |
| Jenkins URL | `http://172.18.0.1:8888` | The Docker bridge gateway that kind pods use to reach the Jenkins host. Check yours with `docker network inspect kind`. |
| Pod label | `jenkins=slave` | Default. |

Click *Test Connection*. It should say "Connected to Kubernetes".

The Jenkins port must be reachable from the kind network. If you use a host
firewall (for example firewalld on Rocky Linux), allow it, or agents stay stuck
at "Waiting for agent to connect".

### 1.4 Create the pod template

Under the same cloud, add a pod template:

| Setting | Value |
|---|---|
| Name / Label | `dind-build-pod` (the `Jenkinsfile` selects the agent by this label) |
| Namespace | `default` |
| Usage | Use this node as much as possible |
| Agent container | `jnlp` (injected by the Kubernetes plugin) |
| Container `dind` image | `docker:dind` |
| Command / Arguments | `sleep` / `9999999` |
| Working directory | `/home/jenkins/agent` |
| Run in privileged mode | enabled |
| Service Account | empty (the pod runs as `default`) |

- The `dind` container must run **privileged**. Without it, the Docker daemon
  cannot start and the image builds fail.
- The container only sleeps, so the Docker daemon does not start by itself.
  The pipeline starts it with `dockerd-entrypoint.sh` and then builds inside
  this container.
- The pod's Service Account stays empty because the build never calls the
  Kubernetes API. Agent pods are temporary: Jenkins creates one per build and
  deletes it when the build ends.

### 1.5 Create the pipeline job

Create a Jenkins pipeline job. The `Jenkinsfile` is already in the repo, so
you do not need to write it. You have two options for the repo the job builds
from:

- **Use my public repo directly:** point the Jenkins job at
  `https://github.com/adwait888-coder/google-microservices`. It is public, so
  Jenkins can clone it without credentials, and the images it builds are the
  same. You still need your own repo for Argo CD (step 1 of Part 3), because
  my GHCR images are private and the manifests must point to yours.
- **Use your own repo:** point the job at your repo, and in the `Jenkinsfile`
  change the `git url` line inside the **Checkout stage** to your repo URL
  (step 1 of Part 3 covers this).

You run the job later, in step 2 of Part 3.

## Part 2: Argo CD RBAC (only for a custom namespace)

- **Argo CD runs in the default `argocd` namespace:** skip this part. The
  official install file already points its ClusterRoleBindings at `argocd`,
  so no extra RBAC is needed.
- **Argo CD runs in another namespace (mine is `gitops`):** the
  ClusterRoleBindings must point to the ServiceAccounts in *your* namespace,
  otherwise sync fails with `forbidden` errors. Replace `gitops` below with
  your Argo CD namespace.

```bash
kubectl create clusterrolebinding argocd-application-controller \
  --clusterrole=argocd-application-controller \
  --serviceaccount=gitops:argocd-application-controller

kubectl create clusterrolebinding argocd-server \
  --clusterrole=argocd-server \
  --serviceaccount=gitops:argocd-server

kubectl create clusterrolebinding argocd-applicationset-controller \
  --clusterrole=argocd-applicationset-controller \
  --serviceaccount=gitops:argocd-applicationset-controller
```

If a command says the binding **already exists**, it is the old one, still
pointing at the old namespace. Delete it and create it again:

```bash
kubectl delete clusterrolebinding argocd-server
# then run the matching "kubectl create clusterrolebinding ..." command again
```

Restart the controller so it picks up the new permissions:

```bash
kubectl rollout restart statefulset argocd-application-controller -n gitops
```

Verify (use your namespace in the second command):

```bash
kubectl get clusterrolebinding | grep argocd
kubectl get application -n gitops
```

## Part 3: Deployment steps

Follow these steps in order. They are the steps I used.

### 1. Point the repo at your own GitHub account

**What I did:** the manifests, `google-microservices-application.yml` and the
`Jenkinsfile` already point to my account (`adwait888-coder`), so I changed
nothing.

**What you need to do:** my GHCR images are private, so you cannot apply
`google-microservices-application.yml` from my repo. Fork or import the repo,
then replace my username with yours. Clone your repo first, then run
everything below from the repo root:

```bash
git clone https://github.com/<your-github-username>/<your-repo-name>.git
cd <your-repo-name>

# See where my username appears (these are the places that will change)
grep -rn "adwait888-coder" . --include=*.yaml --include=*.yml --include=Jenkinsfile

# Replace it with yours. Run only the one that matches your system.

# Linux:
grep -rlE "adwait888-coder" . --include=*.yaml --include=*.yml --include=Jenkinsfile | xargs sed -i 's/adwait888-coder/<your-github-username>/g'

# macOS:
grep -rlE "adwait888-coder" . --include=*.yaml --include=*.yml --include=Jenkinsfile | xargs sed -i '' 's/adwait888-coder/<your-github-username>/g'

# Review the changes
git diff
```

If your repo has a different name than `google-microservices`, also open the
`Jenkinsfile` and change the `git url` line inside the **Checkout stage** to
your repo URL, because the command above only replaces the username. (If your
Jenkins job builds from my public repo instead, you can skip this.)

Now set your Argo CD namespace in `google-microservices-application.yml`. The
command above does **not** change it. Open the file and check these two values:

```yaml
metadata:
  name: online-boutique
  namespace: <your-argocd-namespace>   # where YOUR Argo CD runs (mine: gitops)
spec:
  source:
    repoURL: https://github.com/<your-github-username>/<your-repo-name>   # your repo
```

- **`repoURL`:** the command above only replaced my username. If you forked
  the repo and kept the name `google-microservices`, it is now correct. If you
  imported the repo or gave it a different name, change the repo name at the
  end of this line to your own repo name.
- **`metadata.namespace`:** change it to your Argo CD namespace. If you used the
  default install, that is `argocd`. To find it, run
  `kubectl get pods -A | grep argocd-server`; the first column is the namespace.
  Or run (Linux; on macOS use `sed -i ''`):

  ```bash
  sed -i 's/namespace: gitops/namespace: <your-argocd-namespace>/' google-microservices-application.yml
  ```

Leave `spec.destination.namespace: online-boutique` as it is. That is where
the microservices are deployed, not where Argo CD runs. Argo CD reads the
manifests from the `kubernetes-manifests` folder on the `main` branch.

Commit and push, so Jenkins and Argo CD see the change:

```bash
git add -A
git commit -m "Use my own GHCR images and repo"
git push
```

### 2. Run the Jenkins build

In Jenkins, open your pipeline job and click *Build Now*. The pipeline builds
an image for each service and archives it as `images/<service>.tar.gz`. Wait
until the build finishes successfully.

### 3. Get the image archives onto the machine where you run Docker

The build runs in a temporary agent pod, so the files are not left in the
agent's workspace. Jenkins stores them as archived artifacts of the build.

**What I did (Jenkins and Docker on the same host):** I copied the archived
files from the Jenkins home folder:

```bash
mkdir -p ~/boutique-images
sudo cp /var/lib/jenkins/jobs/<job-name>/builds/<build-number>/archive/images/*.tar.gz ~/boutique-images/
sudo chown "$USER": ~/boutique-images/*.tar.gz
```

- `/var/lib/jenkins` is the default Jenkins home on a package install. If
  yours is different, check *Manage Jenkins -> System Information*
  (`JENKINS_HOME`).
- Multibranch jobs have an extra level: `jobs/<job-name>/branches/<branch>/builds/...`.
- `sudo` is needed because the folder is owned by the `jenkins` user.
- The `Jenkinsfile` keeps artifacts for only the last 2 builds
  (`artifactNumToKeepStr: '2'`), so copy the archives before newer builds
  discard them.

**Other setups you can use:**

- **Download from the Jenkins UI:** open the finished build, click *Build
  Artifacts* and download the files (or *Download all files in zip* and unzip
  it). Use this if Jenkins runs on another machine, or in a container or pod.
- **Docker runs on a remote server (SSH):** browser downloads land on your
  laptop, not on the server, so copy them over:

  ```bash
  ssh <user>@<server-ip> "mkdir -p ~/boutique-images"
  scp ~/Downloads/*.tar.gz <user>@<server-ip>:~/boutique-images/
  ```

Check the archives:

```bash
cd ~/boutique-images
ls *.tar.gz    # you should see 10 archives, one per service except cartservice
```

If you see fewer than 10, one of the service builds failed. Open the Jenkins
build log, fix the failing service, and run the build again before continuing.

`cartservice` is built manually in the next step (see "Problems solved" in the
README).

### 4. Build `cartservice` manually

The Jenkins loop does not find the nested Dockerfile of `cartservice`, so this
image is built by hand. Run this from the **repo root**, not from
`~/boutique-images`:

```bash
docker build -f src/cartservice/src/Dockerfile -t cartservice:latest src/cartservice/src
```

The image stays in your local Docker, so it needs no `docker load`. It is
tagged and pushed together with the others in the next step.

### 5. Push the images to GHCR

Pushing is a manual step, done with your own GitHub account and the token that
has only `write:packages`. Run from the folder that holds the archives
(`~/boutique-images`):

```bash
export GHCR_USER="<your-github-username>"

# Enter the token without echoing it or saving it in shell history
read -s -p "GitHub token: " GITHUB_TOKEN; echo
echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
unset GITHUB_TOKEN

# Load every archive, then tag and push each image
for f in *.tar.gz; do docker load -i "$f"; done
for f in *.tar.gz; do
  name=$(basename "$f" .tar.gz)
  echo "Pushing $name ..."
  docker tag "$name:latest" "ghcr.io/$GHCR_USER/$name:latest"
  docker push "ghcr.io/$GHCR_USER/$name:latest"
done

# cartservice was built manually in step 4, so push it separately
docker tag cartservice:latest "ghcr.io/$GHCR_USER/cartservice:latest"
docker push "ghcr.io/$GHCR_USER/cartservice:latest"

docker logout ghcr.io
```

The loop assumes each archive is named after its service (for example
`frontend.tar.gz` contains the image `frontend:latest`). If you rename the
archives or change the image names in the `Jenkinsfile`, update the loop to
match.

### 6. Deploy with Argo CD

Create the namespace and the image pull secret, then apply the Argo CD
Application:

```bash
export GHCR_USER="<your-github-username>"

# Enter your read:packages token without echoing it or saving it in history
read -s -p "GitHub read:packages token: " GHCR_READ_PAT; echo

kubectl create namespace online-boutique
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username="$GHCR_USER" \
  --docker-password="$GHCR_READ_PAT" \
  -n online-boutique
unset GHCR_READ_PAT

kubectl apply -f google-microservices-application.yml

# Use the same Argo CD namespace you set in google-microservices-application.yml
# (mine is "gitops", the default install uses "argocd")
kubectl get applications -n <your-argocd-namespace>
kubectl get pods -n online-boutique
```

Every Deployment in this repo already sets `imagePullSecrets: ghcr-secret`, so
the secret above is all the pods need.

**Optional:** only if your manifests do NOT define `imagePullSecrets`, attach
the secret to the `default` ServiceAccount instead (affects only new pods that
use `default`):

```bash
kubectl patch serviceaccount default -n online-boutique \
  -p '{"imagePullSecrets":[{"name":"ghcr-secret"}]}'

kubectl rollout restart deployment -n online-boutique
```

### 7. Open the application

`frontend-external` stays `Pending` on kind and Minikube because there is no
load balancer, so use a port-forward:

```bash
kubectl port-forward svc/frontend 8080:80 -n online-boutique
```

Open http://localhost:8080.
