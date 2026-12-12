# CI/CD and GitOps Pipeline for Google Online Boutique

A CI/CD and GitOps pipeline for Google's open-source
[Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)
(11 microservices). Jenkins builds the images on dynamic Docker-in-Docker
agent pods, the images are pushed to GHCR, and Argo CD deploys them from Git.

> **Credit:** The application source code (all 11 microservices) belongs to
> Google and comes from
> [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
> (Apache 2.0). I did not write it.
>
> **My work:** the deployment side. This covers the Jenkins pipeline, the
> Kubernetes RBAC for the build agents, the changes to the Kubernetes
> manifests, and the Argo CD GitOps setup.

Runs on any Kubernetes cluster. Tested on a local **kind** cluster; it also
works on Minikube, kubeadm and managed clusters (EKS, GKE, AKS).

Want to run it yourself? Follow the step-by-step guide in
**[DEPLOY.md](DEPLOY.md)**.

## Architecture

```
Git push -> Jenkins (Kubernetes cloud, JNLP over WebSocket)
              |  dynamic DinD agent pod
              v
        docker build (per service) -> images/<service>.tar.gz (artifacts)
              |
              v
        docker load -> tag -> push to GHCR (manual, with your own token)
              |
              v
        Argo CD watches this repo -> deploys GHCR images to the cluster
```

## What I built

- **Jenkins pipeline** (`Jenkinsfile`): runs on dynamic Docker-in-Docker agent
  pods created through the Jenkins Kubernetes cloud (JNLP over WebSocket) on a
  kind cluster. Builds an image for each service, tags it `latest`, and
  archives it as a tar artifact.
- **Kubernetes RBAC**: a ServiceAccount and ClusterRoleBinding that let the
  Jenkins controller create and manage the agent pods. Jenkins authenticates
  with this ServiceAccount's token.
- **Docker-in-Docker instead of the host Docker socket**, so the host Docker
  socket is never exposed to the builds. (The DinD container itself runs
  privileged, so run it on a cluster you control.)
- **Push to GHCR**: the archived images are loaded, tagged and pushed with
  plain `docker` commands.
- **Manifest changes**: every service's manifest now pulls from GHCR, with
  updated image paths and image pull secrets.
- **Argo CD Application** (`google-microservices-application.yml`): GitOps
  delivery with automated sync, prune and self-heal.

## Problems solved

- **Build failures on two Node.js services** (`currencyservice`,
  `paymentservice`): switched the base image from Alpine to Debian Bookworm to
  get `make` and `gcc`.
- **`cartservice`**: its Dockerfile sits in a nested folder
  (`src/cartservice/src`), which the pipeline's loop does not pick up, so this
  image is built manually.

## Security: least privilege

Jenkins holds **no registry credentials**. It only builds and archives
images. Pushing is a separate step done with a token that has only
`write:packages`, entered without echo and passed through stdin. No token is
stored in Jenkins or in this repository.

## The application (by Google)

![Architecture of microservices](docs/img/architecture-diagram.png)

| Home page | Checkout screen |
|-----------|-----------------|
| ![Home page](docs/img/online-boutique-frontend-1.png) | ![Checkout](docs/img/online-boutique-frontend-2.png) |

## Deployment screenshot (my work)

### Application deployed: all pods Running
![All pods Running](docs/screenshots/pods-running.jpeg)

## Tech stack

Jenkins, Docker (DinD), GHCR, Kubernetes (kind), Argo CD, Bash, Git, GitHub,
Rocky Linux

## Original project docs

Architecture, service descriptions and other deployment options (Terraform,
Istio, Gemini shopping assistant) are in the
[upstream repository](https://github.com/GoogleCloudPlatform/microservices-demo).
