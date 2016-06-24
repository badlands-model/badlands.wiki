## Assumptions

* You're running OS X El Capitan. These instructions are tested on OS X 10.11.5.
* You're using [Homebrew](http://brew.sh/) as your package manager

## Installation steps

1. Install Homebrew, if you haven't already

  See http://brew.sh/. In short, run this at the terminal:

      /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

2. Install Homebrew packages

        brew install open-mpi

3. Install Anaconda

  The easiest way to get the Python dependencies is to install Anaconda. Download it from https://www.continuum.io/downloads. Get the Python 2.7 Mac OS X 64-bit installer. At the time of writing, this can be downloaded from http://repo.continuum.io/archive/Anaconda2-4.0.0-MacOSX-x86_64.pkg

4. Create a new Anaconda environment

  From the command line:

      ~/anaconda/bin/conda create --name pybadlands jupyter h5py markupsafe numba singledispatch backports_abc certifi jsonschema ipyparallel path.py matplotlib pandas scipy

  This will install most of the Python dependencies.

5. Activate the Anaconda environment

  In order to use pyBadlands, you will need to do this each time you open a terminal.

      source ~/anaconda/bin/activate pybadlands

6. Install the remaining Python dependencies

  These packages are not included with Anaconda and must be installed separately.

      pip install mpi4py zmq git+https://github.com/badlands-model/triangle plotly python-mpltoolkits.basemap
      pip install ez_setup
      pip install gflex

7. Download pyBadlands and pyBadlands-Companion

        git clone https://github.com/badlands-model/pyBadlands.git
        git clone https://github.com/badlands-model/pyBadlands-Companion.git

8. Compile pyBadlands

        cd pyBadlands/pyBadlands/libUtils
        make
        cd -

9. Install pyBadlands and pyBadlands-Companion

        pip install -e pyBadlands
        pip install -e pyBadlands-Companion

## Usage

When you want to enter the pyBadlands environment, from the terminal:

    ~/anaconda/bin/activate pybadlands

## Examples

Once the pyBadlands environment is active, you can run the example notebooks like so:

    cd pyBadlands/Examples
    DYLD_LIBRARY_PATH=<absolute path to your installation>/pyBadlands/pyBadlands/libUtils/ jupyter notebook

The notebook will probably open in your web browser automatically. If not, you can open it at http://localhost:8888 . 
