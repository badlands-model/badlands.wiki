> In progress

## Assumptions

* You're running OS X El Capitan
* You're using [Homebrew](http://brew.sh/) as your package manager

## Steps

Install Homebrew packages.

    $ brew tap homebrew/versions
    $ brew install llvm36

We use ```virtualenv``` to contain the Python dependencies.

    $ pip install virtualenv
    $ virtualenv venv
    $ source venv/bin/activate

Install Python dependencies.

    $ pip install enum34 setuptools
    $ 

* TODO