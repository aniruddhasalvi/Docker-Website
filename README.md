# Docker Website with GitHub Actions

## Project Overview
A simple static website hosted using Nginx and Docker.

## Technologies Used
- Linux
- Docker
- Nginx
- Git
- GitHub
- GitHub Actions

## Project Files
- index.html - Website homepage
- Dockerfile - Builds the custom Nginx image
- .github/workflows/docker-build.yml - CI pipeline

## CI Pipeline
The GitHub Actions workflow automatically:
1. Checks out the repository.
2. Builds the Docker image.
3. Starts a test container.
4. Tests the website using curl.
5. Stops and removes the test container.

## Learning Outcome
Practiced Docker containerization, Git version control,
GitHub Actions, YAML, and automated CI testing.