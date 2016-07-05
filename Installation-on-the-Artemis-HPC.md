If you need help getting started with Artemis, there are regular training courses and course notes at the bottom of http://sydney.edu.au/research_support/hpc/training/index.shtml .

1. Activate the software that pyBadlands depends on.

        module purge  # Clear your environment
        module load python/2.7.10  # pyBadlands runs on Python 2.7
        module load cmake/3.4.0  # LLVM requires CMake for compilation
        module load gcc/6.1.0  # LLVM requires newer gcc than default

2. Install LLVM

        wget http://llvm.org/releases/3.8.0/llvm-3.8.0.src.tar.xz
        tar xvfJ llvm-3.8.0.src.tar.xz
        mkdir llvmbuild
        cd llvmbuild
        CC=gcc cmake ../llvm-3.8.0.src
        cmake --build .

3. Create a virtualenv to work in

        virtualenv pybadlands-env

4. Activate the virtualenv

You need to rerun this anytime you want to use the pyBadlands Python environment.

        source pybadlands-env/bin/activate

5. Install Python dependencies

Compilation will take a while.

        pip install --upgrade pip
        pip install enum34

  ...

6. Check out pyBadlands and Companion

      git clone https://github.com/badlands-model/pyBadlands.git
      git clone https://github.com/badlands-model/pyBadlands-Companion.git

7. Compile pyBadlands

      cd pyBadlands/pyBadlands/libUtils
      make
      cd -

8. Install pyBadlands and pyBadlands-Companion

      pip install -e pyBadlands
      pip install -e pyBadlands-Companion

## Usage

When you want to enter the pyBadlands environment, from the terminal:

    source activate pybadlands-env

## Examples

Once the pyBadlands environment is active, you can run the example notebooks like so:

    cd pyBadlands/Examples
    LD_LIBRARY_PATH=<absolute path to your installation>/pyBadlands/pyBadlands/libUtils/ jupyter notebook

As there is no GUI environment, you can access your notebook through an SSH tunnel. For example:

    ssh your_unikey@hpc.sydney.edu.au -L8888:localhost:8888

will map port 8888 on the HPC login node to ```localhost:8888``` on your computer. You can then open http://localhost:8888 to work with the notebook. Do some quick tests to ensure that your model is running correctly, but don't spend too long; if you put excessive load on the login nodes you will be kicked off.

## Running a batch job

TODO
