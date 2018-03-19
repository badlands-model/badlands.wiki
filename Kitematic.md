# Using Kitematic to Simplify Docker Deployment

Docker allows us to distribute pre-built applications which are hosted in a virtual machine and are therefore platform independent. This simplifies things for us (only one platform we need to support) and for the users (you get a universal binary with complete reproducibility across platforms). However, if you are not running on a native linux machine, you have to understand the way docker works before being able to access the binary.

Docker allows us to provide a single image to our users but not a consistent user experience. *Kitematic* is a Docker-supported user interface which allows users to discover and run Docker containers and interact with them in a predictable manner. With *Kitematic* you can download and run the pyBadlands containers through a gui which provides clickable links to the notebook server.

# Getting started

Launching *Kitematic* for the first time brings up an app-store-like list of available containers. pyBadlands is available through the Docker hub and so can be discovered by searching:

<div align="center">
    <img width=400 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/kitematic.png" alt="kitematic pyBadlands" title="Run Kitematic and search for pyBadlands."</img>
</div>

Clicking Create on the `pybadlands-demo` container will automatically download it and launch into the default configuration. This container is tested code from the release branch. If you want a specific version, check out the tags (at the moment we don’t have a history of past releases though !). This container is a rolling build which is updated from the development branch whenever there are changes. You can rename your container from the General / Settings tab which is not such a bad idea if you are using the latest build of a development branch because the container, once created, is an immutable snapshot of that version of the code.

<div align="center">
    <img width=400 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/runkitematic.png" alt="run kitematic pyBadlands" title="Once pyBadlands is running, you will see a web-preview under the Home tab. In the windows alpha version this will be blank, but clicking on it will open the correct container in your browser."</img>
</div>

Once pyBadlands is running, you will see a web-preview under the Home tab. In the windows alpha version this will be blank, but clicking on it will open the correct container in your browser.

The pyBadlands container is set to serve up the User Guide (notebooks) by default. If you click on the web-preview it will launch your default browser with the appropriate IP address and port (you can change the port in the settings if you want).

<div align="center">
    <img width=800 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/docker.png" alt="docker pyBadlands" title="The web browser opens to the default IP address and port for the virtual machine running the pyBadlands notebooks."</img>
</div>

# How to work with your own notebooks using *Kitematic*

It does not make sense to keep all of your own work inside the virtual environment. If you want to manage your own data and keep notebooks synchronised / versioned in your own repository, and collaborate with others using shared space, then you can connect this space through to the virtual environment visible to the pyBadlands machine.

This is done through the settings tab of the container

<div align="center">
    <img width=400 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/volume.png" alt="docker pyBadlands volume" title="Allowing the outside world into the container by mounting a local directory."</img>
</div>

When the workspace is set to no folder, all data is written within the container itself. When you choose a folder in the outside world, this is the default workspace which the pyBadlands environment uses. Notebooks can be run from within that directory or its sub-directories and can also be accessed from the standard filesystem. If you have data which you want to share between different containers, you can point them all to some common space. The usual caveats apply though if you have several machines trying to use common files or write to a common directory.

You can access the contents of the `/workspace` volume to save any changes you make within the container because *Kitematic* tries to mount these locally in a default location see [https://kitematic.com/docs/managing-volumes/](https://kitematic.com/docs/managing-volumes/) for details. You need to click the volume first to prompt the program to do this.