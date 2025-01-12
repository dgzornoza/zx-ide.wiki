## Basic knowledge

### Images
- **What they are**: Immutable files that contain everything needed to run an application, including the operating system, libraries, and application code.

- **What they are used for**: Serve as templates to create containers. They ensure consistency in application deployment, as the same image will produce the same container in any environment.

### Containers
- **What they are**: Running instances of Docker images. They are isolated environments that run applications with all their dependencies.

- **What they are used for**: Enable running applications in isolated and consistent environments. They facilitate application portability across different environments and improve resource management.

### Volumes
- **What they are**: Storage areas managed by Docker that are used to persist data generated and used by containers.

- **What they are used for**: Allow data to persist beyond the life of the container. They make it easy to share data between containers and separate data from the container's image.

## Basic commands
The basic management of docker is done through commands, however depending on the installation, you may have UI such as docker-desktop. There is also the possibility of using the '[vscode-docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)' extension to manage docker. Here are the basic commands, using docker-desktop or the vscode extension they can be managed visually.

## Containers

```bash

# list containers ('-a' list all containers, running or stopped)
docker ps -a

# start/stop container
docker start <id or name>
docker stop <id or name>

# delete container (should be stopped)
docker rm <id or name>
```

To remove containers that have not been used in a while and free up memory, you can run the following command:

```bash
# (168h = 7 days)
docker container prune --filter "until=168h"
```

## Images

```bash
# list images
docker image ls

# remove image
docker rmi <id or name>


```

## Volumes

```bash

# list containers ('-a' list all containers, running or stopped)
docker ps -a

# list images
docker image ls

# list volumes
docker volume ls


```





