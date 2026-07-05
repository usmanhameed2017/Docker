# DOCKER

- **Docker** is an open-source platform that allows developers to package an application along with all its dependencies into a portable unit called a container.

- It ensures that the application runs consistently across different environments, eliminating "it works on my machine" issues.

- Docker improves portability, simplifies deployment, and makes applications easier to build, test, and scale.

## DOCKER IMAGES VS DOCKER CONTAINERS

- **A Docker Image** is a `read-only` blueprint or template that contains everything required to run an application, including the application code, runtime, libraries, dependencies, and configuration.

- Docker image compressed an entire application just like andriod SDKs.

- **A Docker Container** is a running instance of a Docker image. When a container is created, Docker uses the image as a blueprint and provides an isolated environment where the application executes.

### How does a Container get created from an Image?

The process is simple:

1. Build a Docker image from a Dockerfile.

2. Store the image locally or in a container registry.

3. Run the image using the docker run command.

4. Docker creates a new container from that image and starts the application inside it.

- A single Docker image can be used to create multiple independent containers, each running in its own isolated environment.

---

### Common Docker Commands

#### Build a Docker Image

```bash
docker build -t my-image .
```

**Explanation:**

* `docker build` → Builds a Docker image from a Dockerfile.
* `-t` → Assigns a tag (name) to the image.
* `my-image` → The name of the Docker image.
* `.` → Specifies the current directory as the build context, where the Dockerfile and application source code are located.

---

#### Run a Docker Container

```bash
docker run -it -p 8000:8000 my-image
```

**Explanation:**

* `docker run` → Creates and starts a new container from an image.
* `-i` → Keeps STDIN open, allowing interaction with the container.
* `-t` → Allocates a pseudo-terminal for an interactive shell.
* `-it` → Commonly used together to run a container interactively.
* `-p 8000:8000` → Maps port `8000` on the host machine to port `8000` inside the container.
* `my-image` → The Docker image used to create the container.

---

#### Start an Existing Container

```bash
docker start containerId
```

or

```bash
docker start containerName
```

**Explanation:**

* `docker start` → Starts an existing stopped container.
* `containerId` or `containerName` → The ID or name of the container to start.

---

#### Stop a Running Container

```bash
docker stop containerId
```

or

```bash
docker stop containerName
```

**Explanation:**

* `docker stop` → Gracefully stops a running container.
* `containerId` or `containerName` → The ID or name of the container to stop.

---

#### Run a Container with a Custom Name

```bash
docker run -it -p 8000:8000 --name my-container my-image
```

**Explanation:**

* `--name` → Assigns a custom name to the container instead of Docker generating a random one.
* `my-container` → The custom name for the container.
* `my-image` → The image from which the container is created.

> Note: Using meaningful container names makes it easier to manage containers with commands such as `docker start`, `docker stop`, `docker logs`, and `docker exec`.

#### Show list of all images

```bash
docker images
```

#### Show list of running containers

```bash
docker ps
```

#### Show list of all containers

```bash
docker ps -a
```