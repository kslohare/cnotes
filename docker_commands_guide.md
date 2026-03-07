```text
I’ll organize the major command components of Docker step-by-step. Think of Docker like a kitchen:

Image → Recipe

Container → Dish cooked from the recipe

Dockerfile → Instructions to create the recipe

Docker Compose → Full restaurant menu that starts many dishes together

Below are the main Docker command groups with examples and short explanations.

```

# Docker Commands Guide (Top 25 Most Used)

This guide provides the **25 most commonly used Docker commands** with
short explanations and examples.\
Docker is a containerization platform used to build, ship, and run
applications in isolated environments called containers.

------------------------------------------------------------------------

# 1. Check Docker Version

``` bash
docker --version
```

Shows the installed Docker version.

------------------------------------------------------------------------

# 2. View Docker System Information

``` bash
docker info
```

Displays system-wide information such as number of containers, images,
storage driver, CPU and memory usage.

------------------------------------------------------------------------

# 3. Search for an Image

``` bash
docker search nginx
```

Searches Docker Hub for available images.

------------------------------------------------------------------------

# 4. Pull an Image

``` bash
docker pull nginx
```

Downloads an image from Docker Hub to your local machine.

------------------------------------------------------------------------

# 5. List Docker Images

``` bash
docker images
```

Shows all images stored locally.

------------------------------------------------------------------------

# 6. Remove an Image

``` bash
docker rmi nginx
```

Deletes an image from your system.

------------------------------------------------------------------------

# 7. Build Image from Dockerfile

``` bash
docker build -t my-app .
```

Creates a Docker image using the Dockerfile in the current directory.

-   `-t` assigns a tag (name) to the image.

------------------------------------------------------------------------

# 8. Run a Container

``` bash
docker run nginx
```

Creates and starts a container from the nginx image.

------------------------------------------------------------------------

# 9. Run Container in Detached Mode

``` bash
docker run -d nginx
```

Runs the container in background.

------------------------------------------------------------------------

# 10. Run Container with Port Mapping

``` bash
docker run -p 8080:80 nginx
```

Maps port 8080 of the host to port 80 inside the container.

Access using:

    http://localhost:8080

------------------------------------------------------------------------

# 11. Run Container with Name

``` bash
docker run -d --name my-nginx nginx
```

Starts a container with a custom name.

------------------------------------------------------------------------

# 12. List Running Containers

``` bash
docker ps
```

Shows active containers.

------------------------------------------------------------------------

# 13. List All Containers

``` bash
docker ps -a
```

Displays both running and stopped containers.

------------------------------------------------------------------------

# 14. Stop a Container

``` bash
docker stop my-nginx
```

Stops a running container.

------------------------------------------------------------------------

# 15. Start a Container

``` bash
docker start my-nginx
```

Starts a stopped container.

------------------------------------------------------------------------

# 16. Restart a Container

``` bash
docker restart my-nginx
```

Stops and starts the container again.

------------------------------------------------------------------------

# 17. Remove a Container

``` bash
docker rm my-nginx
```

Deletes a stopped container.

------------------------------------------------------------------------

# 18. Force Remove Container

``` bash
docker rm -f my-nginx
```

Removes a running container forcefully.

------------------------------------------------------------------------

# 19. View Container Logs

``` bash
docker logs my-nginx
```

Shows logs produced by the container.

------------------------------------------------------------------------

# 20. Follow Logs in Real Time

``` bash
docker logs -f my-nginx
```

Displays live logs from the container.

------------------------------------------------------------------------

# 21. Execute Command Inside Container

``` bash
docker exec -it my-nginx bash
```

Opens an interactive shell inside the container.

-   `-it` allows interactive terminal access.

------------------------------------------------------------------------

# 22. Mount a Volume (Bind Mount)

``` bash
docker run -v $(pwd)/data:/app/data nginx
```

Shares a local folder with the container.

Local folder → Container folder

------------------------------------------------------------------------

# 23. List Docker Networks

``` bash
docker network ls
```

Displays available Docker networks.

------------------------------------------------------------------------

# 24. Start Services with Docker Compose

``` bash
docker compose up -d
```

Starts containers defined in `docker-compose.yml` in detached mode.

------------------------------------------------------------------------

# 25. Stop Services with Docker Compose

``` bash
docker compose down
```

Stops and removes containers created by Docker Compose.

------------------------------------------------------------------------

# Useful Cleanup Commands

Remove stopped containers:

``` bash
docker container prune
```

Remove unused images:

``` bash
docker image prune
```

Remove all unused resources:

``` bash
docker system prune
```

------------------------------------------------------------------------

# Quick Docker Workflow

Typical development workflow:

1.  Write a Dockerfile
2.  Build an image
3.  Run the container
4.  Check logs
5.  Stop and remove container

Example:

``` bash
docker build -t my-app .
docker run -d -p 5000:5000 my-app
docker ps
docker logs my-app
docker stop my-app
```

------------------------------------------------------------------------

# Summary

Docker command hierarchy:

    docker
     ├── build
     ├── run
     ├── ps
     ├── images
     ├── logs
     ├── exec
     ├── stop
     ├── rm
     ├── network
     └── compose
