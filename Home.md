# Installation Steps
## Prerequisites
1. [Install Docker](https://www.docker.com/community-edition#/download)
1. (On OS X) [Install python via homebrew](http://docs.python-guide.org/en/latest/starting/install/osx). (Some functions require that the TLS version not be less than 1.2, adding complexities to a standard installation, but automatic when installing via homebrew)
## Install
`pip2 install --upgrade git+ssh://git@github.com/broadinstitute/HydrantFC.git`
## Post-installation
* Create a `.fissconfig` file in your `HOME` directory and edit it to set FireCloud defaults (see [FISS README](https://github.com/broadinstitute/fiss))
* Running `hydrant` for the first time will initialize a `.hydrant` directory under your `HOME` directory. The `hydrant.cfg` and `templates.py` files therein may be customized as seen fit (existing variable names in `templates.py` should not be changed).