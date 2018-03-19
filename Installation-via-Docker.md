# pyBadlands & Dockers

Dockers allow developers to create completely self contained, ready to use, portable applications. They are similar to virtual machines, but there are a number of key differences that make the docker system lighter than traditional VMs. In particular, if you are using Linux, a docker container (i.e. a running docker instance) will directly leverage the existing operating system (live in memory), so there is no need for a secondary virtual OS (and the overhead it brings). For users on Mac OS X or Windows, a traditional VM is required to run in the background for the docker instance to utilise, though this is setup and launched automatically.

The other key benefit is the [Docker Hub](http://www.docker.com/products/overview) ecosystem. This service provides two key functions:

- **Automated Builds**: Whenever a change is made to the pyBadlands repositories, this triggers the generation of a new docker image build at Docker Hub. The build is created by taking a fresh Linux image (Ubuntu), installing pyBadlands’s dependencies, and then downloading and compiling pyBadlands.
- **Image Publication**: Once the automated build process is complete, the fully baked image is made available at Docker Hub. Users can obtain this image directly via the command line (see below). This allows users to obtain the very latest development version of the code immediately, and to update trivially. Stable versions of the code will also be made available (soon), and can easily be selected at the command line.

Our Docker Hub page is here:  
[https://hub.docker.com/r/badlandsmodel/pybadlands-demo/](https://hub.docker.com/r/badlandsmodel/pybadlands-demo/)

# Getting setup for dockers

Installation instructions for various platforms is provided at Docker Hub:
[http://docs.docker.com/engine/installation/](http://docs.docker.com/engine/installation/)

On *Windows & OS X*, [Kitematic’s](http://www.docker.com/products/overview) is a simple installation software which helps you get Docker running on your system and let you control your app containers from a graphical user interface (GUI). Following/reading the information on this page will give you some useful insights on how to use Docker from the command line... The information given below are adapted from [Underworld2](http://www.underworldcode.org) blog post. 

# Using pyBadlands dockers

We are ready to use our pyBadlands docker.

*Windows & OS X*: Make sure your docker-machine VM is up and running! The easiest way to start the docker-machine is to use the *Docker QuickStart Terminal*. This will launch the docker-machine VM (creating it first if necessary), and also setup various environment variables within the terminal. For Windows the *Docker QuickStart Terminal* requires that virtualization be enabled, which can be done in the BIOS settings when you boot your machine.

Now let’s run pyBadlands. We will launch a new docker container using the `docker run` command:

```bash
    $ docker run -p 8888:8888 badlandsmodel/badlands-demo
```

This command will create a new *container* using the **badlandsmodel/badlands-demo** image. Note that it will first check to see if the image exists locally, and otherwise will download a copy from the Docker Hub. This will only happen the first time you run the command; subsequent execution will use the downloaded image. Once the new instance is created, Jupyter notebooks is launched within the container. Note that we also pass an option of the form `-p host_port:docker_port` which tells docker to perform a port mapping from the docker instance to the host. This allows you to use your native web browser to access the active docker notebook instance at **http://localhost:8888/** (Windows & OS X users see below).

<div align="center">
    <img width=800 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/docker.png" alt="docker pyBadlands" title="Jupyter notebook running inside a docker container."</img>
</div>

*Windows & OS X*: Note that you are actually running your dockers within the docker-machine VM, so you need to browse to the address of the VM **not** localhost. In the example above you would open http://192.168.99.100:8888/ in your browser where the ip address is 192.168.99.100. To find out the address of your docker-machine, you should run `docker-machine ip default` from within your Docker Quickstart Terminal. Here we’ve assumed that your *docker-machine* is named ‘default’ (which in most cases it should be), but if that does not seem to be working, you can determine the name of your *docker-machine* by running `docker-machine active`.

# Containers and Images

It is important to understand the difference between these two docker objects.

- **Containers**: [Containers](https://en.wikipedia.org/wiki/Operating-system-level_virtualization) are a form of virtualisation. Unlike traditional virtual machines, containers do not encapsulate the entire operating system, only a smaller layer on top of the base operating system. A [Docker container](https://en.wikipedia.org/wiki/Docker_(software)) is simply a particular implementation of this concept.

- **Images**: Images are essential snapshots of containers at a particular instance. By taking a snapshot of a container, developers are able to completely encapsulate the environment necessary to run an application. Images are the objects published to the Docker Hub. They are read-only.

When a user executes docker run, effectively they are creating a **new** container, the starting point of which is the docker image originally obtained from the Docker Hub. This container may be used ephemerally (with execution effectively restarting from the image each time), or may be retained and modified (as is more typical for traditional VM use). For pyBadlands dockers, ephemeral usage is usually the most natural choice.

You may convince yourself of these details using the `docker images` and `docker ps` commands. The former command will list the docker images you have available locally, while the latter will list all your containers. If you have already ran an pyBadlands docker (as we did earlier using the `docker run` command), you should have a local copy of the badlandsmodel/badlands-demo image:

```
$ docker images
REPOSITORY                      TAG                 IMAGE ID            CREATED             SIZE
badlandsmodel/pybadlands-demo   latest              3997af402e38        43 hours ago        2.211 GB
```

Likewise, you will have created a new container for each time you used `docker run`:

```
$ docker ps -a
CONTAINER ID        IMAGE                                  COMMAND                  CREATED             STATUS              PORTS                     NAMES
5a1a03ccc62c        badlandsmodel/pybadlands-demo:latest   "/usr/local/bin/tini "   25 hours ago        Up 25 hours         0.0.0.0:32771->8888/tcp   pybadlands-demo
```

Note that we used the **-a** option which lists **all** containers, including those which are no longer running. From the `STATUS` column, we can see that only a single container is currently running. The `IMAGE` column shows which image the container was derived from. Exited containers may be restarted using the `docker start` command, while you may remove containers you no longer require using `docker rm`. Similarly, redundant images may be deleted using `docker rmi`.

# Launching pyBadlands dockers

Let’s take a closer look at the `docker run` command:

```
$ docker help run
Usage:	docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

Run a command in a new container

  -d, --detach=false              Run container in background and print container ID
  -i, --interactive=false         Keep STDIN open even if not attached
  -p, --publish=[]                Publish a container's port(s) to the host
  --rm=false                      Automatically remove the container when it exits
  -t, --tty=false                 Allocate a pseudo-TTY
  -v, --volume=[]                 Bind mount a volume
```

Only the more immediately useful options are listed above. For the full list, run `docker help run`.

Returning to the earlier example,

```bash
    $ docker run -p 8888:8888 badlandsmodel/badlands-demo
```

you may note that we selected the `badlandsmodel/badlands-demo` image, but no command was specified to run in the container. In this case, a default command is instead executed. This default is specified by the developer at image creation time. For the pyBadlands docker, the default behaviour is to launch `Jupyter notebooks` via the jupyter notebook command, and so the above is equivalent to

```
$ docker run -p 8888:8888 badlandsmodel/badlands-demo jupyter notebook
```

The instances created above come prepackaged with pyBadlands example notebooks as well as pyBadlands toolbox (aka the **companion**) which reside within the docker containers, but what if you want to run your own notebooks or python scripts? Well it is possible to upload your models via the Jupyter notebooks web interface, but this far from ideal. A better approach is to use the `-v` option to bind a local (ie host) directory to a directory within the container. In effect, this will allow your docker instance to seamlessly act upon files which reside on the host machine.

```
$ docker run -p 8888:8888 -v $PWD:/workspace/volume/my_data badlandsmodel/badlands-demo
```

The volume mapping binding option takes the form `-v host_directory:docker_directory`. In this example, we map the current execution directory to the `/workspace/my_data` directory within the docker. Note that we have used the `PWD` environment variable as a shortcut to the current directory absolute path. You should find that the running notebook instance now displays the files that exist in the current host directory. Any file modification and/or creation will be recorded to the host machine (in the current execution directory).

Direct python (non-notebook) usage is also very straightforward:

```
$ docker run -v $PWD:/workspace/volume/my_data badlandsmodel/badlands-demo python YourLocalScript.py
```

In this instance, the generated container will run the command python `YourLocalScript.py`. Note that for the script `YourLocalScript.py` to be available inside the container, we still need to use the -v option to make the local directory accessible to the container.

As a final usage example, we will run an interactive docker container by simply launching a bash shell:

```
$ docker run -v $PWD:/workspace/volume/my_data -p 8888:8888 -i -t badlandsmodel/badlands-demo /bin/bash
```

For interactive usage, it is necessary to include the `-i` and `-t` options. You should find yourself at the prompt of a bash shell inside the pyBadlands docker container. We have still include both the directory mapping (to access files on the host), and the port mapping (should you wish to launch a notebook). The pyBadlands installation may be found at `/build/pyBadlands`, while as per your volume mapping, your host files should be accessible at `/workspace/volume/my_data`. Note that you are the root user, so have full privileges, but don’t have to worry about breaking things as you can simply discard the current container and start again! The pyBadlands docker image is based off a Ubuntu distribution, so `apt-get` may be used to install any further packages (remember to first run `apt-get update`).

# Other hints

*Windows & OS X*: If you are encountering difficulties running docker commands, restarting your docker-machine (using **docker-machine restart default**) may be necessary.

*Windows*: You may need to turn the firewall off when installing the *Docker QuickStart Terminal*. Note that some issues have been encountered with using the alpha version of *Kitematic* for Windows 7, hopefully they will fix these in the full release. In the meantime the *Docker QuickStart Terminal* does work in Windows 7 using the instructions above.

# Further reading

- [https://www.docker.com/what-docker](https://www.docker.com/what-docker)
- [https://en.wikipedia.org/wiki/Docker](https://en.wikipedia.org/wiki/Docker)