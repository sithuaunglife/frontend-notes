# Docker

## Facts
- Docker builds application images and runs them as containers.
- Docker Compose is a tool to run multiple containers together.
- Docker Compose creates and manages networks that allow containers in the same application to communicate with each other.
- Docker Compose does not auto rebuild production builds, it only runs dev servers with volume-mounted code that hot reloads.
- Hot reload means a development server watches source files and updates the app instantly without rebuilding.
- Volumes sync files into the container, hot reload is done by the dev server.
- Without volumes, hot reload does not work in Docker dev environments.
- <docker-compose.yml> is used to define and run multiple Docker containers together.
- If building locally, you do not need `docker login`. If building and pushing to Docker Hub or another registry, you must first run `docker login`, then use `docker push username/myapp:latest` to push the built image.
- Package manager, Node.js, and Docker version mismatches can cause dependency conflicts and deployment build failures due to different environment behaviors.
- Our source code are stored inside docker environment, usually inside nginx container at: `/var/www/html`. So even if the frontend code exists on local machine, the app actually runs inside docker container environment. That is why dependencies sometimes need to install inside container instead of local machine.
- When running Next.js in Docker (especially on WSL2/Docker Desktop), newly created routes may return 404 because filesystem events from mounted volumes are not reliably propagated to Watchpack. Even restarting containers may not resolve the issue. Setting ```WATCHPACK_POLLING=true``` at `docker-compose.yml` `environment` forces Watchpack to poll the filesystem, ensuring new routes are detected and preventing unexpected 404 errors.
- Building and Publishing a Custom Docker Image: You can build your own Docker image using a Dockerfile. After building the image, tag it with the appropriate image name and version. Log in to a container registry, such as GitHub Container Registry (GHCR). Push the tagged image to the registry. You can then pull and use that image on other machines or deployment platforms.
- Platform differences: Docker images can be built for different CPU architectures (AMD64 and ARM64), either individually or together using multi-platform builds.
- Before pushing an image to Docker Hub, GitHub Container Registry (GHCR), or AWS ECR, tag it with the target registry repository name.
- Docker uses the Dockerfile in the current directory by default, even if other Dockerfiles exist in different directories.
- Larger Docker images consume more storage and bandwidth, increasing costs when pushing, pulling, and distributing images, especially at scale.

## Syntax
**Heading**
```js 
 <!-- code here -->
```
- Description

## Terminal Commands
### Docker

**Docker compose run**
```bash
docker compose up
```
- It run the docker compose.


**Docker compose run in detach mode**
```bash
docker compose up -d
```
- It run the docker compose in detach mode.

 
**Docker compose stop**
```bash
docker compose down
```
- It stop the docker compose. It is used with docker compose running in detached mode not normal docker compose run.


**Docker compose run and build**
```bash
docker compose up --build
```
- It run the docker compose and build. ```--build``` is needed when image-related things changed. 


**Building local Docker image using the Dockerfile in the current directory**
```bash
docker build -t myapp:1.0.0 .
```
- `-t myapp:1.0.0` — Assigns the image name myapp and version tag 1.0.0.
- `.` — Specifies the Build Context (the directory sent to the Docker daemon for building the image).
- Builds the Docker image locally without pushing it to a registry.


**Multi-arch build (AMD64 target)**
```bash
docker buildx build \
  --platform linux/amd64 \
  -t myapp:latest \
  --push .
```
- ```--push``` → sends directly to registry
- ```-t``` already tags the image
- `--platform linux/amd64` — Builds the image for AMD64 architecture.
- useful for CI/CD
- common in Coolify workflows


- `docker pull <image-name>:<tag>` — Downloads the specified image and tag from a container registry to your local machine.
- `docker pull ghcr.io/<username>/<image-name>:<tag>` — Pulls a container image from GitHub Container Registry (GHCR) to your local machine.


**Running Docker Container**
```bash
docker run -d \
  --name my-web \
  -p 8080:80 \
  nginx:alpine
```
- `docker run -d` — Creates and runs a container in the background.
- `--name my-web` — Assigns the container the name my-web.
- `-p 8080:80` — Maps host port 8080 to container port 80.
- `nginx:alpine` — Specifies the Nginx Alpine image to run.


- `docker run --rm -it <image>` Runs an interactive container and automatically removes it when the process exits.
- `docker exec -it <container-name> <command>` — Opens an interactive terminal inside a running container so you can execute commands.
- `docker exec <container-name> <command>` — Executes a command directly inside a running container without opening an interactive terminal session.
- `docker ps` — Lists currently running containers.
- `docker ps -a` — Lists all containers, including stopped containers.
- `docker start <name|id>` — Starts a stopped container.
- `docker stop <name|id>` — Stops a running container.
- `docker rm <name|id>` — Removes a stopped container.
- `docker rm -f <name|id>` — Force-stops and removes a running container.


**Dockerfile Example**
```bash
# File: Dockerfile
FROM oven/bun:1-alpine

WORKDIR /app

# Install production dependencies
COPY package.json ./
RUN bun install --production

# Copy source code
COPY . .

# Run as non-root user for security
USER bun

EXPOSE 3000

CMD ["bun", "run", "src/index.ts"]
```
- `FROM oven/bun:1-alpine` — Uses the Bun Alpine image as the base image.
- `WORKDIR /app` — Sets /app as the working directory inside the container.
- `COPY package.json ./` — Copies package.json into the working directory.
- `RUN bun install --production` — Installs production dependencies.
- `COPY . .` — Copies the remaining project files into the container.
- `USER bun` — Runs the application as a non-root user for security.
- `EXPOSE 3000` — Documents that the application uses port 3000.
- `CMD ["bun", "run", "src/index.ts"]` — Specifies the default command to start the application.


- `docker buildx create --name mybuilder --use` Creates a Buildx builder named `mybuilder` and switches to it.
- `docker login` Authenticates with the container registry before pushing images.
- `docker login ghcr.io -u <username>` Authenticates with GitHub Container Registry using your GitHub username and password/token.
- `aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com` Retrieves an authentication token from AWS ECR and passes it to Docker for login. Requires AWS CLI configuration and valid AWS credentials.


**Tagging Docker Images for a Registry**
```bash
docker tag <local-image>:<local-tag> <registry-username>/<repo-name>:<version>
```
- `docker tag` — Creates another tag pointing to the same local image.
- `<local-image>:<local-tag>` — Specifies the existing local image.
- `<registry-username>/<repo-name>:<version>` — Specifies the target repository name and tag.


- `docker tag <image-name> <username>/<image-name>:1.0.0` Tags the image for a Docker Hub repository.
- `docker tag <image-name> <username>/<image-name>:latest` Creates an additional `latest` tag pointing to the same image.
- `docker tag <image-name> ghcr.io/<username>/<image-name>:1.0.0` Tags the image for GitHub Container Registry.
- `docker tag <image-name> <account-id>.dkr.ecr.<region>.amazonaws.com/<image-name>:1.0.0` Tags the image using the AWS ECR registry URL and repository name.
- `docker push <username>/<image-name>:1.0.0` Push specific version.
- `docker push <username>/<image-name>:latest` Push latest tag.

## Tools
- Podman: A container engine similar to Docker that builds, runs, and manages container images and containers.


