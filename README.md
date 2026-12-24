# CodeAlpha_docker-web-server

A containerized Nginx web server built with Docker for **CodeAlpha DevOps Task 4**.

## Project Structure
- `Dockerfile` — Builds the Nginx image and copies the custom site and configuration.
- `index.html` — Static web page served by Nginx.
- `nginx.conf` — Custom Nginx server configuration.

## Build & Run Commands
```bash
# Build the Docker image
docker build -t codealpha-web-server .

# Run the container in detached mode on port 8080
docker run -d --name web-server -p 8080:80 codealpha-web-server

# Check container status & logs
docker ps
docker logs web-server

# Inspect container health & processes
docker inspect web-server
docker top web-server

# Stop and remove the container
docker stop web-server
docker rm web-server
