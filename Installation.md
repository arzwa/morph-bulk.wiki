## Installing `morphbulk`

If you have Python installed, installing morphbulk is rather straightforward as it is an ordinary python (3.5) package
(NB: it was not tested with other python versions). Please also note that only Linux based operating systems are supported (tested on Ubuntu 16.04). To install, clone the repository and run:

    pip install ./morphbulk/ 

If it worked you should now be able to run morphbulk. Test it by running `morphbulk --help` and evaluate whether the output
looks like a help message. Sometimes the system doesn't allow the entry point creation, so if you get something like a `command not found` error, try running the CLI directly by navigating in the morphbulk directory and running `python ./morphbulk.py --help`, which should give you a nice help message.

## Installing MORPH (v1.0.6) 

Installing MORPH can be somewhat more of a hassle, but normally it should go without problem. The following commands should do:

    cd morphbulk/morph-v1.0.6/build/release
    ./cmake_
    make

MORPH has several dependencies, namely:
- CMake
- boost: filesystem iostreams system serialization
- gsl
- yamlcpp

If the compilation would break on a missing dependency, please install them.
At the time of writing, `gsl` and `yamlcpp` can be installed on aptitude-using systems using the following commands:

    sudo apt-get install libgsl-dev
    sudo apt-get install libyaml-cpp-dev

After compilation check if the installation succeeded by running the `morph` executable.
You should get the following synopsis:

    USAGE: morphc path/to/config.yaml path/to/joblist.yaml path/to/output_directory top_k [--output-yaml]

    top_k = max number of candidate genes to save in outputted rankings
    --output-yaml = when specified, rankings are saved in yaml format, otherwise they are saved in plain text format

    RETURN CODES:
          0: No error
          1: Generic error
          2: GOI contains gene with invalid name

    Exception: Invalid argument count

Please put `morph` in your path environment variable as this will make usage of `morphbulk` easier.



    