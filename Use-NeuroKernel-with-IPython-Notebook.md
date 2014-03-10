
The IPython notebook is a web-based interactive python environment, which allows users to execute code, display text and mathematical equations, and plot figures in a single page. Neurokernel takes the advantage of the IPython notebook, and provides a handful of examples in the IPython notebook for various neural circuits from artificial neural network to sensory modalities of the fruit fly. To dive deeper into the IPython notebook, one can go to its official [website](http://ipython.org/notebook).

### Start IPython Notebook Server ###
To start an IPython notebook server in command line, one can simply type,

    $ ipython notebook --pylab inline

The optional argument `--pylab inline` will allow figures to be embedded nicely in the output cell. Now, suppose we want to run the IPython notebook in the background, and keep it running even when the terminal connection is closed, we can then do

    $ nohup ipython notebook --pylab inline &

The above command runs an IPython notebook server in the background, and redirects its output to `nohup.out`. By default, the IPython notebook server is run on port _8888_. We can change the port number to any other available port number by creating a custom profile of the IPython notebook. To do so, type,

    $ ipython profile create nbserver

A file named `ipython_notebook_config.py` will be created in `$HOME/.ipython/profile_nbserver` with all fields commented. We are now ready to change the port number. Open the newly created custom profile, find the line

    #c.NotebookApp.port = 8888

and replace _8888_ with your preferable number. For more details about customizing the IPython notebook, please go to the [IPython notebook document](http://ipython.org/ipython-doc/rel-1.1.0/interactive/public_server.html).

### Use IPython Notebook via SSH Tunnel ###
Most of the time, people perform computation tasks on remote clusters, and use X window system to render GUI on a local machine. Since IPython notebook is web-based, one can simply resolve the rendering issue by creating an SSH tunnel from one's local machine to a remote cluster that forwards connections from one's local machine to whatever port is being used by the IPython notebook server instance running on a remote cluster. To establish SSH tunnel, run `SSH` with the `-L` flag,

    $ ssh -L remoteport:localhost:localport the.remote.cluster

For example, suppose we want to forward port _9999_ from a local machine to port _8888_ on the remote machine xxx.yyy.zzz which runs an IPython notebook server on port _8888_, type

    $ ssh -L 8888:localhost:9999 xxx.yyy.zzz

Then navigate to `localhost:9999` (or `127.0.0.1:9999`) to access notebooks on the remote machine.