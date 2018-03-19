# Running parallel models

Your **pyBadlands** simulations may be executed in parallel by simply invoking the ```RemoteModel``` Class within your notebook. The MPI execution will occur within the container. This is simply done by replacing:

    from pyBadlands.model import Model as badlandsModel

with:

    from pyBadlands.remote import RemoteModel as badlandsModel

and the models should run in parallel automatically.

*Windows & OS X*: You may need to ensure your *docker-machine* is configured to allow access to multiple CPU cores. Note that the standard Docker setup leverages **VirtualBox** for virtualisation, so you will need to access the VirtualBox configuration panel.

While not currently applicable to large scale parallel simulation, early research into using dockers across HPC facilities shows promise.

# RemoteModel

```RemoteModel``` is designed to provide the same interface as Model, except that it wraps up a cluster of remote nodes.

This is intended to be completely transparent to you. Ideally, you should be able to substitute RemoteModel for Model and everything will run in parallel with no code changes required.

<div align="center">
    <img width=500 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/remote.png" alt="remote Badlands" title="running a remote Model."</img>
</div>

## Model class

```Model``` is a Python class which wraps up all of the operations required to run the **pyBadlands** model. You will normally interact with it through three methods:

* ```__init__()```: initialise the model
* ```load_xml()```: load an XML configuration file
* ```run_to_time()```: run the model to a specified year

```RemoteModel``` provides exactly the same interface, but it abstracts away the complexities of running these operations on a cluster of machines.

## Cluster design

```RemoteModel``` uses a master-slave architecture where one master node (running the RemoteModel) controls a number of slave nodes (running the Model proper). 

## Differences

```__init__``` on RemoteModel expects that an [**IPython Parallel MPI cluster**](https://ipython.org/ipython-doc/3/parallel/parallel_process.html) is already running with profile name '**mpi**'. You can change the name of the cluster by passing in a different name for the '**profile**' parameter.

## Accessing properties of the Model objects

```Model``` keeps a lot of internal state. Unfortunately, that means that the state is spread across the remote nodes and is not easily accessible to the user of the ```RemoteModel``` object.

If ```remote``` is your ```RemoteModel``` object, the **IPython Parallel View** object is stored in ```remote._view```. You can access the remote nodes through this. The Model object running on the remote nodes is stored in the '**model**' variable in the remote namespace. For example, to retrieve the variable '**input**' from a remote, you would use something like:

```
    remoteModel._view['model.input']
```

This will return the value of '**input**' for each of the remote nodes in a list.

pyBadlands generally stores the same state on all remote nodes. As a shortcut, ```RemoteModel``` will forward any missing attribute accesses to the first remote Model object. You can type something like:

```
    remote.input
```

in exactly the same way you would

```
    model.input
```

and get the same result - assuming that you want node 0. In this way, ```RemoteModel``` and ```Model``` will behave exactly the same (from the programmer's point of view) most of the time.