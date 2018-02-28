# Installation Steps
## Prerequisites
* [Install Docker](https://www.docker.com/community-edition#/download)
* [Python 2.7 (3 is coming!)](https://www.python.org/downloads)
## Install
`pip2 install --upgrade git+ssh://git@github.com/broadinstitute/HydrantFC.git`
## Optional Post-Installation steps
* Create a `.fissconfig` file in your `HOME` directory and edit it to set FireCloud defaults (see [FISS README](https://github.com/broadinstitute/fiss))
* Running `hydrant` for the first time will initialize a `.hydrant` directory under your `HOME` directory. The `hydrant.cfg` and `templates.py` files therein may be customized as seen fit (existing variable names in `templates.py` should not be changed).