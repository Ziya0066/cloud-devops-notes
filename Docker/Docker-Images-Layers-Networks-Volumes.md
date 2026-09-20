# Docker Notes — Simple and Complete

These notes cover every topic from my handwritten pages, with command spellings corrected and a few technical corrections clearly marked.

## 1. Main focus while writing a Dockerfile

Try to keep the final Docker image small. An image of 2–3 GB is usually not a good result unless the application truly needs that much data.

Why smaller images are useful:

- They take less disk space.
- They are faster to pull and push.
- Containers can be deployed faster.
- They usually contain fewer unnecessary packages.

We can use a `slim` or Alpine-based image when it supports our application. Alpine is a small Linux distribution. For example, for a Java application, use a trusted Java runtime image with a small variant if one is available.

> Smallest is not always best. The image must still contain the libraries and tools required by the application.

---

## 2. Basic Dockerfile for a Java application

```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /my-app
COPY target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### `FROM`

```dockerfile
FROM eclipse-temurin:17-jre-alpine
```

- Selects the base image.
- A base image already has the basic operating-system files and, in this example, a Java runtime.
- A Dockerfile normally starts with `FROM`.

### `WORKDIR`

```dockerfile
WORKDIR /my-app
```

- Sets `/my-app` as the working directory inside the image.
- The next commands run relative to this directory.
- Docker creates the directory if it does not already exist.
- It keeps the application-related files and commands in one place.

### `COPY`

```dockerfile
COPY target/*.jar app.jar
```

- Copies the JAR file from the build context into the image.
- `target/*.jar` is the source on the host, relative to the build context.
- `app.jar` is the destination inside the current `WORKDIR`, so the full destination becomes `/my-app/app.jar`.

General form:

```dockerfile
COPY <source> <destination>
```

### `EXPOSE`

```dockerfile
EXPOSE 8080
```

- Documents that the application is expected to listen on container port `8080`.
- It is metadata or information for people and tools.
- It does **not** open the port on the host.
- Use `docker run -p` to publish a container port on the host.

### `CMD`

```dockerfile
CMD ["java", "-jar", "app.jar"]
```

- Gives the default command used to start the application.
- This example runs `java -jar app.jar` when the container starts.
- The square-bracket form is called the exec form. Use double quotes in this JSON-style form.

---

## 3. Building the image

```bash
docker build -t boardgame:v1 .
```

- `docker build` builds an image from a Dockerfile.
- `-t boardgame:v1` gives the image the name `boardgame` and tag `v1`.
- The final dot (`.`) means: use the current directory as the build context.
- By default, Docker looks for a file named `Dockerfile` in that context.
- If the Dockerfile has a different name or location, use `-f`:

```bash
docker build -f path/to/Dockerfile -t boardgame:v1 .
```

The build context contains the files that `COPY` and `ADD` can use. A `.dockerignore` file can keep unwanted files out of the context.

---

## 4. Docker image layers and build cache

Docker processes a Dockerfile in order. Each instruction is a build step. Many instructions create a new image layer, while metadata instructions such as `EXPOSE` do not add a filesystem layer.

Simple mental model:

- `FROM` starts a build stage.
- `RUN`, `COPY`, and `ADD` can change the image filesystem.
- Instructions such as `WORKDIR`, `CMD`, and `EXPOSE` also become part of the image configuration.

### What is cache?

Cache means a result from an earlier build is kept so Docker can reuse it later.

Example:

- The first build may take 14 seconds because Docker performs all the steps.
- A second build may take only 1 second if the instructions and required files have not changed.
- Docker reuses the unchanged cached steps.
- If one step changes, Docker rebuilds that step and usually the steps after it.

This is why the order of Dockerfile instructions matters. Put stable work before frequently changing files when possible.

Cached layers are available locally for later builds until the cache is removed.

---

## 5. Creating and running a container

```bash
docker run -d --name c1 -p 8080:8080 boardgame:v1
```

Meaning:

- `docker run` creates and starts a new container from an image.
- `-d` runs it in detached mode, which means in the background.
- `--name c1` names the container `c1`.
- `-p 8080:8080` publishes the port using this order:

```text
host-port:container-port
```

- `boardgame:v1` is the image and tag.

Detached mode does not show the application output continuously in the terminal. Check it with:

```bash
docker logs c1
docker logs -f c1
```

`-f` follows the new log output.

### Container-name conflict

Docker does not allow two containers to have the same name, even if the first one is stopped. If the name already exists, either remove/rename the old container or use a new name.

```bash
docker rm c1
```

### Running the same application in another container

Change the container name and the host port:

```bash
docker run -d --name c2 -p 8085:8080 boardgame:v1
```

Both containers can listen on port `8080` internally because they have separate network namespaces. Their host ports are different: `8080` and `8085`.

---

## 6. Image tags and image IDs

Use a tag before pushing an image to Docker Hub or another registry:

```bash
docker tag boardgame:v2 <dockerhub-username>/boardgame:v2
```

General Docker Hub format:

```text
username/repository:tag
```

General private-registry format:

```text
registry-url/repository/image:tag
```

Example:

```bash
docker tag boardgame:v2 registry.example.com/team/boardgame:v2
```

Important:

- A tag is a readable reference or label for an image.
- Adding another tag to the same image does **not** change its image ID.
- Rebuilding after the image content changes can produce a new image ID.
- Tags such as `v1` and `v2` help us identify versions, but a tag can be moved to another image later.

---

## 7. Public and private registries

Docker Hub is a public registry service, although it also supports private repositories.

### Login to Docker Hub

```bash
docker login
```

or:

```bash
docker login -u <dockerhub-username>
```

Depending on the setup, Docker may open a browser-based login flow.

### Login to a private registry

```bash
docker login private-registry.example.com
```

If a password or access token must be used in automation, do not write it directly in the command or store it as plain text in a script. Use `--password-stdin` or the secret system provided by the CI/CD platform.

### Push the tagged image

Docker Hub:

```bash
docker push <dockerhub-username>/boardgame:v2
```

Private registry:

```bash
docker push registry.example.com/team/boardgame:v2
```

---

## 8. Entering a running container

```bash
docker exec -it <container-name-or-id> /bin/sh
```

- `docker exec` runs a command inside an already-running container.
- `-i` keeps standard input open.
- `-t` gives an interactive terminal.
- `/bin/sh` starts a shell that exists in most small Linux images.
- Use `/bin/bash` only if Bash is installed in the container.

Example:

```bash
docker exec -it c1 /bin/sh
```

---

## 9. `COPY` vs `ADD`

### `COPY`

```dockerfile
COPY source destination
```

- Copies local files or directories from the build context into the image.
- It is simple and predictable.
- Prefer `COPY` for normal file copying.

### `ADD`

```dockerfile
ADD source destination
```

`ADD` can do everything needed for basic local copying, but it has extra features:

- It can download a file from a remote URL.
- It can automatically unpack a recognized **local tar archive** into the destination.
- Newer Dockerfile syntax can use extra `ADD` options for specific cases.

> Correction to the handwritten line: do not assume that every ZIP file or remote archive will be downloaded and extracted automatically. A normal ZIP file is not treated the same as a local tar archive. When you only need to copy a file, use `COPY`.

---

## 10. `RUN`

```dockerfile
RUN npm install
```

- Runs a command while the image is being built.
- The result becomes part of the image.
- It can install packages or application dependencies.
- It normally runs as the current Dockerfile user. That is often `root` until a `USER` instruction changes it.
- `RUN` is not the command that starts every time the container runs. `CMD` and `ENTRYPOINT` handle startup.

Examples:

Alpine Linux:

```dockerfile
RUN apk update && apk add --no-cache curl
```

Ubuntu or Debian:

```dockerfile
RUN apt-get update && apt-get install -y curl
```

In Alpine we use `apk`. In Ubuntu/Debian we use `apt` or `apt-get`.

---

## 11. `CMD` vs `ENTRYPOINT`

These instructions define what happens when a container starts.

### Easy way to remember

- `ENTRYPOINT` = main executable.
- `CMD` = default command, or default arguments for the entrypoint.

Example:

```dockerfile
ENTRYPOINT ["echo"]
CMD ["Ziya"]
```

When the container starts, Docker combines them:

```text
echo Ziya
```

So the output is:

```text
Ziya
```

### If there is no `ENTRYPOINT`

The value in `CMD` becomes the default command.

```dockerfile
CMD ["echo", "Hi"]
```

```bash
docker run <image-name>
```

Output:

```text
Hi
```

Text placed after the image name replaces the Dockerfile's `CMD`:

```bash
docker run <image-name> echo Ziya
```

Now `echo Ziya` runs instead.

### Overriding `ENTRYPOINT`

`CMD` is easy to replace at runtime. `ENTRYPOINT` is not replaced by normal trailing arguments, but it can still be overridden explicitly:

```bash
docker run --rm --entrypoint echo <image-name> "Love you"
```

This prints:

```text
Love you
```

### Multiple `CMD` instructions

Do not write multiple `CMD` instructions expecting all of them to run. If a Dockerfile contains more than one `CMD`, only the last one is used.

### `--rm`

```bash
docker run --rm <image-name>
```

`--rm` automatically deletes the container when it exits. It does not delete the image.

---

## 12. Creating a custom base image

We can create an image containing the tools and packages we commonly need, then use that image in the `FROM` line of another Dockerfile.

Example idea:

```dockerfile
FROM my-custom-java-base:v1
```

This can be useful inside a team, but the base image must be maintained and updated for security fixes.

---

## 13. Multi-stage Dockerfile

Suppose we want an image for a Java application. Maven and many dependencies are needed to build the application, but the running container may need only the final JAR and a Java runtime.

If we install every build tool in the final image, the image becomes larger. A multi-stage build separates the build environment from the runtime environment.

### Basic idea

```dockerfile
FROM <builder-image> AS build
# Build the application here

FROM <runtime-image>
COPY --from=build <built-file> <destination>
```

- Stage 1 is named `build`.
- It contains the compiler/build tool and dependencies.
- Stage 2 is the final runtime image.
- `COPY --from=build` copies only the required output from the earlier stage.
- The final image does not need to contain Maven or the full source tree.

### Complete Java example

```dockerfile
FROM maven:3.9-eclipse-temurin-17-alpine AS build
WORKDIR /app
COPY . .
RUN mvn package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

In the handwritten version, Maven was installed manually in an Alpine build stage:

```dockerfile
RUN apk update && apk add --no-cache maven
RUN mvn package
```

That idea works when the selected base image and package repositories provide Maven. Using an official Maven builder image is usually simpler.

---

## 14. Docker networking

### Can two containers communicate using container names?

Yes, when they are attached to the same **user-defined network**. Docker provides name-based discovery on a user-defined bridge network.

Create a network:

```bash
docker network create app-net
```

Start two containers on it:

```bash
docker run -d --name app1 --network app-net <image-1>
docker run -d --name app2 --network app-net <image-2>
```

From `app2`, the name `app1` can be used to reach the first container, as long as the application and port are available.

### Find which network a container is connected to

```bash
docker inspect <container-name-or-id>
```

Look under `NetworkSettings` and `Networks`.

For a shorter output:

```bash
docker inspect -f '{{json .NetworkSettings.Networks}}' <container-name-or-id>
```

---

## 15. Apache document root note

On a normal Apache HTTP Server installation on RHEL, the common default document root is:

```text
/var/www/html
```

Files stored there can be served by Apache when the configuration and permissions allow it.

Do not assume every Apache container image uses the same path. For example, the official `httpd` container image commonly uses:

```text
/usr/local/apache2/htdocs
```

Always check the documentation for the image you are using.

---

## 16. Docker volumes

Data written only inside a container's writable layer can disappear when that container is removed. Docker volumes store data outside that writable layer.

Important: Docker-managed volumes usually continue to exist after a container is deleted unless they are removed separately. This lets a new container reuse the data.

There are three storage methods in these notes:

1. Anonymous volume
2. Named volume
3. Bind mount

### 16.1 Anonymous volume

An anonymous volume is created without giving it a useful name yourself.

```bash
docker run -d -v /data/logs alpine sleep infinity
```

- `/data/logs` is the mount path inside the container.
- Docker creates the volume and gives it a random ID-like name.
- It is useful when the container needs external storage but we do not plan to refer to that volume by a chosen name later.
- It can remain after the container is removed, so unused anonymous volumes may need cleanup.

Another example from the notes:

```bash
docker run -d -v /app/data alpine sleep infinity
```

Without `sleep infinity` or another long-running process, a basic Alpine container exits as soon as its default command finishes.

### 16.2 Named volume

Use a named volume when you want to identify and reuse it later.

Create one:

```bash
docker volume create myvol
```

List volumes:

```bash
docker volume ls
```

Use it in a container:

```bash
docker run -d -v myvol:/app/data busybox sleep infinity
```

General format:

```text
-v volume-name:container-path
```

Another example:

```bash
docker run -d -v myvol:/data/logs alpine sleep infinity
```

The same named volume can later be attached to another container.

### 16.3 Bind mount

A bind mount maps a specific file or directory on the host machine directly into the container.

Example:

```bash
docker run -d \
  --mount type=bind,src=/home/user/logs,dst=/app/logs \
  <image-name>
```

Short `-v` form:

```bash
docker run -d -v /home/user/logs:/app/logs <image-name>
```

Meaning:

- `/home/user/logs` is the real folder on the host or VM.
- `/app/logs` is the folder visible inside the container.
- A file added or changed in the host folder appears in the container folder.
- A file written to the mounted container folder appears on the host.

Benefit from the notes: if we place or update a file in the VM's `logs` directory, the change is reflected in the container's mounted `logs` directory.

Be careful: the container may be able to change or delete host files through a writable bind mount.

---

## 17. Quick comparison: anonymous volume, named volume, and bind mount

| Type | Example | Managed by | Best use |
| --- | --- | --- | --- |
| Anonymous volume | `-v /app/data` | Docker | Storage that does not need a chosen reusable name |
| Named volume | `-v myvol:/app/data` | Docker | Persistent data that should be easy to identify and reuse |
| Bind mount | `-v /host/path:/app/data` | You through the host filesystem | Direct sharing between a known host path and a container |

---

## 18. Quick interview-style answers

### What is Docker build cache?

Docker build cache stores results from earlier build steps. If an instruction and its inputs have not changed, Docker can reuse the cached result and complete the next build faster.

### What is a Docker image layer?

An image is built from ordered, read-only layers. Filesystem-changing Dockerfile instructions can add layers, and Docker reuses compatible layers across builds and images.

### What is the difference between `CMD` and `ENTRYPOINT`?

`ENTRYPOINT` defines the main executable. `CMD` provides the default command or default arguments. Runtime arguments easily replace `CMD`; `ENTRYPOINT` requires `--entrypoint` to replace it explicitly.

### What is the difference between `ADD` and `COPY`?

`COPY` copies local files and directories. `ADD` has extra behavior such as fetching remote URLs and unpacking recognized local tar archives. Prefer `COPY` for normal copying.

### How do two containers talk using names?

Attach both containers to the same user-defined Docker network. Docker then provides name-based discovery, so one container can use the other container's name.

### Does `EXPOSE 8080` publish the port?

No. `EXPOSE` documents the intended container port. `docker run -p host-port:container-port` publishes it on the host.

### Why use a multi-stage build?

It keeps compilers, Maven, source code, and other build-only dependencies out of the final runtime image. This usually makes the final image smaller and cleaner.

### Why use a named volume?

A named volume stores persistent data outside the container's writable layer and is easy to identify and reuse with another container.

---

## 19. Official references

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker build cache](https://docs.docker.com/build/cache/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker storage](https://docs.docker.com/engine/storage/)
- [Bridge networking](https://docs.docker.com/engine/network/drivers/bridge/)

## 20. The Logbook
I also share my Linux, Docker, cloud, and DevOps learning journey on my Hashnode blog, The Logbook. Each post is based on the topics I practise and understand along the way.

Link to my blog: [The Logbook](https://thelogbook.hashnode.dev/)
