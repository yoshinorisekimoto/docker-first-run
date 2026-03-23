# Docker First Run

## What I did
- Installed Docker Desktop
- Ran a container using nginx
- Accessed it via localhost:8080

## Commands
```bash
docker run -d -p 8080:80 nginx
docker ps
docker stop 82f3bc0cf9554e14e7d15fe974d201fbadbec0fe377407e5463224033e7c00c0# docker-first-run
My first Docker hands-on experience

## Result

I successfully ran an Nginx container and accessed it via browser:

http://localhost:8080

This confirmed that the container was running correctly.

## Key Takeaways

- Docker simplifies environment setup
- Applications run consistently across environments
- Containers can be started and stopped instantly

## Why this matters

This experience helped me understand how Docker simplifies application deployment and enables consistent environments.

## Build My Own Image

I also created a simple HTML file and packaged it into my own Docker image using a Dockerfile.

## Build My Own Image

I also created a simple HTML file and packaged it into my own Docker image using a Dockerfile.

### Files
- index.html
- Dockerfile

### Dockerfile
```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html

##Commands
docker build -t my-nginx .
docker run -p 8080:80 my-nginx

##Result

I successfully served my own HTML content through a Docker container at:
http://localhost:8080

This helped me understand not only how to run an existing image, but also how to build and run my own image.

## Why this matters

This experience helped me understand how Docker simplifies application deployment and ensures consistency across environments.
