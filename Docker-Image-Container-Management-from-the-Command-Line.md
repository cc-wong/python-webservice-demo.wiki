# Image management
> [!NOTE]
> All commands below are run at the project root directory unless otherwise stated.

## Create new image
```
docker build -t python-webservice-demo:test .
```
This command creates an image on this project with name `python-webservice-demo` and tag `test`.

# Container management
For the following example commands,
* Source image: `python-webservice-demo:test`
* Container name: `python-ws-demo`
## List all existing containers
```
docker container ls --all
```
## Create a new container
```
docker container create -p 5000:5000 -e LOG_LEVEL=DEBUG --name python-ws-demo python-webservice-demo:test
```
This command publishes the container to port 5000 and provides an environment variable `LOG_LEVEL` with value `DEBUG`.
## Start a container
```
docker start python-ws-demo
```
## Stop a container
```
docker stop python-ws-demo
```
## Delete a container
```
docker container rm python-ws-demo
```

# References
* <https://docs.docker.com/reference/cli/docker/container/create/>