This section illustrates common use cases with a local Docker instance.

# Image management
> [!NOTE]
> All commands below are run at the project root directory unless otherwise stated.

## List all existing images for this project
```
docker images python-webservice-demo*
```
This command assumes that all images were either created with the command `docker compose up --build -d` or explicitly assigned the name `python-webservice-demo` upon creation by `docker build`.

## Create new image
```
docker build -t python-webservice-demo:test .
```
This command creates an image on this project with name `python-webservice-demo` and tag `test`.

## Delete image
```
docker image rm python-webservice-demo:test
```
This command deletes the image with name `python-webservice-demo` and tag `test`.

# Container management
## List all existing containers
```
docker container ls --all
```

## Create a new container
```
docker container create -p 5000:5000 -e LOG_LEVEL=DEBUG --name python-ws-demo python-webservice-demo:test
```
This command publishes the container from image `python-webservice-demo:test` to port 5000, setting environment variable `LOG_LEVEL` to `DEBUG`.

## Start a container
```
docker start python-ws-demo
```
This command starts the container with name `python-ws-demo`.

## Stop a container
```
docker stop python-ws-demo
```
This command stops the container with name `python-ws-demo`.

## Delete a container
```
docker container rm python-ws-demo
```
This command deletes the container with name `python-ws-demo`.

# References
* From Docker docs
  - [docker image build](https://docs.docker.com/reference/cli/docker/image/build/)
  - [docker image ls](https://docs.docker.com/reference/cli/docker/image/ls/)
  - [docker container create](https://docs.docker.com/reference/cli/docker/container/create/)