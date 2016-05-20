pyBadlands support execution on MPI clusters using ```mpirun```. See [mpi_example.py](https://github.com/badlands-model/pyBadlands/blob/master/Examples/mpi_example.py) for an example.

In short, you need to write a simple wrapper script to manipulate the Model object. Each MPI node will have its own Model instance. ```mpi_example.py``` is an example of that script. You can then run the wrapper script through ```mpirun``` like so:

    mpiexec -n 4 python mpi_example.py 10000

to run across four nodes for 10000 years.
