## Prebuilt binary image

Mirrorbits does not yet have an official image in docker hub. The next release will be supported.

## Dockerfile

The repository contains a `Dockerfile` to dockerize the mirrorbits server and the CLI. Everything is self contained and it is a great way for testing and development since you do not need to setup a complete environment by hand.

The only external components required on the host machine are a Redis container and the path to a repository that will be mounted inside the mirrorbits container.

First step, we need a Redis server:

    $ docker run --name redis -d redis

Then we need to build the mirrorbits docker image. From within the mirrorbits source directory:

    $ docker build -t mirrorbits .

Now we need to start the container using:
* a link to the redis instance (created previously)
* a local path that contains the repository that will be served by mirrorbits

You just need to replace `/path/to/repo/on/host` in the following line:

    $ docker run --name mirrorbits --link redis:redis -v /path/to/repo/on/host:/srv/repo -i -t mirrorbits

Mirrorbits should start indexing your repository and should be listening on port 8080. To find out the IP address of that container you can use the following command:

    $ docker inspect --format '{{ .NetworkSettings.IPAddress }}' mirrorbits

To validate that the container is running correctly, you can open your web browser to `http://<container_ip>:8080/?mirrorstats`, this should display an empty world map.

Finally you can use the CLI to add your first mirror:

    $ docker exec -i -t mirrorbits /bin/bash`
    $ mirrorbits version
    Version: v0.3-104-g59ba21b
    Build: 59ba21b-master
    GoVersion: go1.7.4
    Operating System: linux
    Architecture: amd64
    Gomaxprocs: 4
    $ mirrorbits add
    
    Usage: mirrorbits add [OPTIONS] IDENTIFIER

    Add a new mirror
    [...]

