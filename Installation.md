### Prerequisites

Neurokernel requires at least one NVIDIA GPU and CUDA 4.0 or later installed. Some of the examples assume
the presence of multiple GPUs, but may be modified to use a single GPU at the expense of performance.
The [mpi](https://github.com/neurokernel/neurokernel/tree/mpi) branch of Neurokernel also requires [OpenMPI](http://www.open-mpi.org) 1.8.4 or later built with CUDA support. 

### Installation

Download the latest Neurokernel code as follows:

```
$ git clone https://github.com/neurokernel/neurokernel.git
```

Since Neurokernel requires a fair number of additional packages to run, it is recommended that it either be installed in a [virtualenv](http://www.virtualenv.org) or [conda](http://conda.io) environment. Follow the relevant instructions below.

#### Virtualenv

Create a new virtualenv and install several required dependencies:

```
$ pwd
/home/username
$ virtualenv NK
...
$ ./NK/bin/pip install cython numpy numexpr tables
```

Once these have been installed, install Neurokernel by running its `setup.py` script; this will automatically download and install the remaining dependencies:

```
$ ~/NK/bin/python ~/neurokernel/setup.py develop
```

This will link the source code in `~/neurokernel` into the `NK` virtualenv so that any changes you make to the former can be immediately run in the latter without having to reinstall the source code.
You should now be able to run the examples using the virtualenv. For instance:

```
$ pwd
/home/username/neurokernel
$ cd examples/intro
$ ~/NK/bin/python intro_demo.py
```

#### Conda

_Note that conda packages are currently only available for 64-bit Ubuntu 14.04. If you would like packages for another distribution, please submit a request to the [Neurokernel developers](http://github.com/neurokernel/neurokernel/issues)._

First, install the `libibverbs1`, `libnuma1`, `libpmi0`, `libslurm26`, and `libtorque2` packages; these are required by the conda OpenMPI package. You also need to make sure that CUDA has been installed in `/usr/local/cuda`.

Install conda by either installing [Anaconda](https://store.continuum.io/cshop/anaconda/) or [Miniconda](http://conda.pydata.org/miniconda.html) and create an (almost) empty conda environment:

```
conda create -n NK system
```

Make sure that your `~/.condarc` file contains the following so that conda can find the packages required by
Neurokernel:

```
channels:
- https://conda.binstar.org/neurokernel/channel/ubuntu1404
- defaults
```

Activate the new conda environment and install the `neurokernel_deps` package; this will automatically install all of the other packages required by Neurokernel:

```
source activate NK
conda install neurokernel_deps
```

Install Neurokernel in the conda environment as follows:

```
cd ~/neurokernel
python setup.py develop
```

This will link the source code in `~/neurokernel` into the `NK` conda environment so that any changes you make to the former can be immediately run in the latter without having to reinstall the source code.