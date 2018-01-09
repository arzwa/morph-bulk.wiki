## Install morph-bulk using Singularity (recommended)

The easiest way to install morph-bulk is using the Singularity container.
Singularity uses a container concept similar to Docker. Singularity
containers can be used to package entire scientific workflows, software
and libraries, and even data. Install Singularity following the
instructions here: http://singularity.lbl.gov/index.html

If you have singularity installed, you can create the `morph-bulk` image
using the following command (assuming you are inside the cloned repository):

    sudo singularity build morph-bulk.simg morph-bulk.shub

This will create the `morph-bulk.simg` image file. Now you can use
`morph-bulk` like you would do normally but bear in mind that instead of
calling the `morph-bulk` executable directly, you now have to run

    singularity exec morph-bulk.simg morph-bulk <command>

You can test you're installation by running an analysis on the example
directory inside the morph-bulk repository.

    singularity exec morph-bulk.simg morph-bulk pipeline -r1 5 -r2 10 -nt 100 ./example/ zosma ./zosma.go.tsv ./pipeline_out/

If this runs smoothly, everything is installed correctly.
## Installing `morph-bulk`
## Install morph-bulk the classical way

### The python package

If you have Python installed, installing morph-bulk is rather straightforward as it is an ordinary python (3.5) package
(NB: it was not tested with other python versions). We suggest you install morph-bulk in a fresh <a href='https://virtualenv.pypa.io/en/stable/'>virtual environment</a>. If you're not acquainted with virtual environments, check it out, it makes python life easier. Please also note that only Linux based operating systems are supported (tested on Ubuntu 16.04). To install, clone the repository and run:

    pip install ./morph-bulk/ 

If it worked you should now be able to run morph-bulk. Test it by running `morph-bulk --help` and evaluate whether the output
looks like a help message. Sometimes the system doesn't allow the entry point creation, so if you get something like a `command not found` error, try running the CLI directly by navigating in the morph-bulk directory and running `python ./morphbulk.py --help`, which should give you a nice help message.

### Installing MORPH (v1.0.6) 

Installing MORPH can be somewhat more of a hassle, but normally it should go without problem. The following commands should do:

    cd morph-bulk/morph-v1.0.6/build/release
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

To install the `boost` libraries, easiest way is:
    
    sudo apt-get install libboost-all-dev

If you would also lack the `cmake` library then run:

    sudo apt-get install cmake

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

Please put `morph` in your path environment variable as this will make usage of `morph-bulk` easier.

## Testing your installation

We suggest you follow the [Tutorial](tutorial) that can be found on this wiki to see if everything works fine on your system. However if you're impatient and want to test whether you're `morph-bulk` and `morph` installation went correctly you could run the following test:

```
morph-bulk pipeline -r1 5 -r2 10 -nt 100 /absolute_path_to/morph-bulk/example/ zosma ./zosma.go.tsv ./pipeline_out/
``` 

from within the example directory. If all goes well this should finish without errors in about one minute.