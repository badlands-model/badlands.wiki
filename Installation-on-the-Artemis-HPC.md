If you need help getting started with Artemis, there are regular training courses and course notes at the bottom of http://sydney.edu.au/research_support/hpc/training/index.shtml .

## Installation

Like for OS X, we use Anaconda to simplify installation of dependencies.

1. Activate the software that pyBadlands depends on.

        module purge  # Clear your environment
        module load openmpi-gcc/1.10.3  # used to install mpi4py

1. Install Anaconda

        wget http://repo.continuum.io/archive/Anaconda2-4.1.0-Linux-x86_64.sh
        bash ~/Downloads/Anaconda2-4.0.0-MacOSX-x86_64.sh

  I chose not to install to ```.bashrc```, but it's up to you.

2. Set up Anaconda environment and install packages

        conda create --name pybadlands jupyter h5py markupsafe numba singledispatch backports_abc certifi jsonschema ipyparallel path.py matplotlib pandas scipy basemap

3. Activate the Anaconda environment

  In order to use pyBadlands, you will need to do this each time you open a terminal.

      export PATH=/home/your_unikey/anaconda2/bin:$PATH
      source activate pybadlands

4. Install the remaining Python dependencies

  These packages are not included with Anaconda and must be installed separately.

      pip install mpi4py zmq git+https://github.com/badlands-model/triangle plotly
      pip install ez_setup
      pip install gflex

5. Check out pyBadlands and Companion

        git clone https://github.com/badlands-model/pyBadlands.git
        git clone https://github.com/badlands-model/pyBadlands-Companion.git

6. Compile pyBadlands

        cd pyBadlands/pyBadlands/libUtils
        make
        cd -

7. Install pyBadlands and pyBadlands-Companion

        pip install -e pyBadlands
        pip install -e pyBadlands-Companion

## Usage

When you want to enter the pyBadlands environment, from the terminal:

    export PATH=/home/your_unikey/anaconda2/bin:$PATH
    source activate pybadlands

## Examples

Run a short command line test like so:

    cd pyBadlands/Examples
    LD_LIBRARY_PATH=/home/your_unikey/pyBadlands/pyBadlands/libUtils/ python mpi_example.py 5000

Don't worry about the MPI warnings at this stage.

You can also run notebooks:

    cd pyBadlands/Examples
    LD_LIBRARY_PATH=/home/your_unikey/pyBadlands/pyBadlands/libUtils/ jupyter notebook

As there is no GUI environment, you can access your notebook through an SSH tunnel. For example:

    ssh your_unikey@hpc.sydney.edu.au -L8888:localhost:8888

will map port 8888 on the HPC login node to ```localhost:8888``` on your computer. You can then open [http://localhost:8888](http://localhost:8888) to work with the notebook. Do some quick tests to ensure that your model is running correctly, but don't spend too long; if you put excessive load on the login nodes you will be kicked off.

## Running a batch job

TODO
