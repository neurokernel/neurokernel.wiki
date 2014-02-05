### Prerequisites

Neurokernel requires at least one NVIDIA GPU and CUDA 4.0 or later installed. Some of the examples assume
the presence of multiple GPUs, but may be modified to use a single GPU at the expense of performance.

### Installation

Download the latest Neurokernel code as follows:

```
$ git clone https://github.com/neurokernel/neurokernel.git
```

It is recommended that Neurokernel be installed in a [virtualenv](http://www.virtualenv.org). Create a virtualenv and install [numpy](http://www.numpy.org) manually:

```
$ pwd
/home/username
$ virtualenv NK
...
$ ./NK/bin pip install numpy
```

Once numpy is in place, run Neurokernel's installation script; it should automatically download and install other Python dependencies:

```
$ cd neurokernel/
$ ../NK/bin/python setup.py install
```

You should now be able to run the examples using the virtualenv. For instance:

```
$ pwd
/home/username/neurokernel
$ cd examples/intro
$ ~/NK/bin/python intro_demo.py
```
