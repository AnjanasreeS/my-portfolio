## CI/CD Pipeline

This project uses GitHub Actions for Continuous Integration:

- On every push to the `main` branch:
  - Docker image is automatically built
  - Image is pushed to Docker Hub
  - Image: `anjanasree/portfolio-website:latest`

## How to Deploy

1. Pull the image: `docker pull anjanasree/portfolio-website:latest`
2. Run it: `docker run -d -p 80:80 anjanasree/portfolio-website:latest`
