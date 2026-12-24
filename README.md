# Portfolio with Docker and CI/CD

My personal portfolio website, packaged as a Docker image and built, tested and published automatically with GitHub Actions.

![Build and publish](https://github.com/NikaDavita/portfolio-docker/actions/workflows/build.yml/badge.svg)

## How it works

1. I push a change to `main`.
2. GitHub Actions builds the Docker image.
3. The pipeline starts a container and checks that the site responds.
4. If the check passes, the image is published to GitHub Container Registry.

If the build or the check fails, nothing is published.

## Tech stack

- **Docker:** packages the site into an image
- **nginx (Alpine):** serves the static files
- **GitHub Actions:** runs the CI/CD pipeline
- **GitHub Container Registry:** stores the image
- **HTML, CSS, JavaScript:** the website itself

## Run it locally

You need Docker installed.

```bash
git clone https://github.com/NikaDavita/portfolio-docker.git
cd portfolio-docker
docker build -t portfolio .
docker run -d --name portfolio -p 8081:80 portfolio
```

Open http://localhost:8081

To stop and remove the container:

```bash
docker rm -f portfolio
```

## Run the published image

```bash
docker run -d --name portfolio -p 8081:80 ghcr.io/nikadavita/portfolio-docker:latest
```

## Project structure

```
.
├── .github/workflows/build.yml   # CI/CD pipeline
├── Dockerfile                    # image definition
└── website/                      # static site
```

## Background

The first version of this site was hosted on AWS S3 and deployed with GitHub Actions. I rebuilt it with Docker so that it runs the same way on any machine and doesn't depend on one cloud provider.

## Next steps

- Tag images with the commit SHA as well as `latest`
- Scan the image for vulnerabilities in the pipeline
- Deploy the container to a server automatically
