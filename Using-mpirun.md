# Running via `mpirun` on Clusters

The ```RemoteModel``` [class](https://github.com/badlands-model/pyBadlands/wiki/MPI-parallel-processing-on-the-Docker-notebooks) enables you to run the code in parallel directly from the container. 

To run from a cluster however you will need to install **pyBadlands** source and its dependencies on the cluster, for some information on how to install the code on a Linux machine follow the ```Dockerfile``` instructions provided in this [link](https://github.com/badlands-model/pyBadlands/wiki/Quick-install#running-from-source-code).

When installed **pyBadlands** supports execution on MPI clusters using ```mpirun```. The interface between **pyBadlands** and **MPI** is enabled via a **Python** script (see below) which is shipped with the source code ([mpi_example.py](https://github.com/badlands-model/pyBadlands/blob/master/Examples/mpi_example.py)).

```python
#!/usr/bin/env python

# This script shows how to run a model on an MPI cluster. It runs the Crater
# example.
#
# To run this on an MPI cluster, use something like:
#
#     mpiexec -n 4 python mpi_example.py 10000

import os
import re
import sys
import time

from pyBadlands.model import Model

base_path = 'crater'
xml_name = 'crater.xml'

run_years = int(sys.argv[1])

# change into crater data directory
os.chdir(base_path)

start_time = time.time()
model = Model()

print 'loading %s' % xml_name

print model.load_xml(xml_name)

print model.run_to_time(run_years)
print 'run to %s years finished in %s seconds' % (run_years, time.time() - start_time)
```

In short, this simple wrapper script manipulates the `Model` object. Each MPI node will have its own `Model` instance. The script above is an example of that process. You can then run the wrapper script through ```mpirun``` like so:

    mpiexec -n 4 python mpi_example.py 10000

to run across four nodes for 10000 years.