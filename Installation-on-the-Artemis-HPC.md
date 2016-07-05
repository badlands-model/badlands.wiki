1. Activate the software that pyBadlands depends on.

        module load python/2.7.10

1. Create a virtualenv to work in

        virtualenv pybadlands-env

2. Activate the virtualenv

        source pybadlands-env/bin/activate

2. Install Python dependencies

  ...

3. Check out pyBadlands and Companion

      git clone https://github.com/badlands-model/pyBadlands.git
      git clone https://github.com/badlands-model/pyBadlands-Companion.git

4. Compile pyBadlands

      cd pyBadlands/pyBadlands/libUtils
      make
      cd -

5. Install pyBadlands and pyBadlands-Companion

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
