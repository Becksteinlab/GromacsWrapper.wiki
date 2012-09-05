You can download a tar ball of a release but the development branch is typically more useful and I'll only explain here how to work with it.

Clone the repository with git (read only, for write access talk to me)

    git clone git://github.com/orbeckst/GromacsWrapper.git

Switch to the development branch

    cd GromacsWrapper/
    git fetch --all
    git checkout -b develop origin/develop

You're now on the development branch: verify

    git branch

should show

    * develop
      master

Install a standard stack of Python packages (for Ubuntu)

    sudo aptitude install python-setuptools 
    sudo aptitude install python-numpy python-scipy python-matplotlib  ipython

(You should also have [Gromacs](http://www.gromacs) installed.)

Make a **user installation**

    python setup.py install --user

This installs in ``~/.local/lib/python$pyversion`` and this directory is known to Python so that the module is automatically picked up.

Before loading GromacsWrapper, make sure that your Gromacs tools are found, e.g. by installing them in your ``PATH`` or sourcing the ``GMXRC`` file.

The first time you load GromacsWrapper it will ask you to set up some [config files](http://orbeckst.github.com/GromacsWrapper/gromacs/core/config.html) (``~/.gromacswrapper.cfg`` and directories (``~/.gromacswrapper/``):

    import gromacs
    gromacs.config.setup()

You can then edit ``~/.gromacswrapper.cfg`` to adapt your installation and you can add your own templates to the subdirectories of ``~/.gromacswrapper/`` (e.g. for [queuing system templates](http://orbeckst.github.com/GromacsWrapper/gromacs/blocks/qsub.html#queuing-system-templates); see also the [template files that are part of GromacsWrapper](http://orbeckst.github.com/GromacsWrapper/gromacs/core/config.html#location-of-template-files)).