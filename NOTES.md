# Block 1 Lab Notes

## Pipeline architecture

1. The GitHub-hosted runner runs tests, builds the Docker image, and pushes it to a container registry. The self-hosted runner deploys the image because it can reach the Kubernetes cluster.
2. The Docker image is stored in the container registry between CI and CD.
3. A failed rollout or failed deployment health checks trigger a rollback to the previous working version.

## Docker build cache

Docker reused the `npm ci --omit=dev` layer on the second build because `package.json` and `package-lock.json` were unchanged. The source code copy step ran again.

## Docker image size

- Image: `cicd-demo-app:local`
- Disk usage: 368 MB
- Content size: 88.8 MB