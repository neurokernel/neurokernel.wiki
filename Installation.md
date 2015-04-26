### Prerequisites

Neurokernel requires at least one NVIDIA GPU and CUDA 4.0 or later installed. Some of the examples assume
the presence of multiple GPUs, but may be modified to use a single GPU at the expense of performance.
The [mpi](https://github.com/neurokernel/neurokernel/tree/mpi) branch of Neurokernel also requires [OpenMPI](http://www.open-mpi.org) 1.8.4 or later built with CUDA support. 

### Installation

Download the latest Neurokernel code as follows:

```
$ git clone https://github.com/neurokernel/neurokernel.git
```

It is recommended that Neurokernel be installed in a [virtualenv](http://www.virtualenv.org). Create a virtualenv and install several required dependencies:

```
$ pwd
/home/username
$ virtualenv NK
...
$ ./NK/bin pip install cython numpy numexpr tables
```

Once these have been installed, install Neurokernel using `pip`; it should automatically download and install other Python dependencies:

```
$ ~/NK/bin/pip install -e git+./neurokernel#egg=neurokernel
```

You should now be able to run the examples using the virtualenv. For instance:

```
$ pwd
/home/username/neurokernel
$ cd examples/intro
$ ~/NK/bin/python intro_demo.py
```

### Development

If you wish to try modifying Neurokernel's core classes, it's best to install the code as follows:

```
$ cd ~/
$ ~/NK/bin/python ./neurokernel/setup.py develop
```

This will link the source code in `./neurokernel` into the `NK` virtualenv so that any changes you make to the former can be immediately run in the latter without having to reinstall the source code.