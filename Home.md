# Installation Steps
## Prerequisites
1. [Install Docker](https://www.docker.com/community-edition#/download)
1. On OS X, a version of python built with support for TLS 1.2 is required, unfortunately neither the version packaged with OS X, nor the version available via [python.org](https://www.python.org) have this:
    * [Install Xcode](https://itunes.apple.com/us/app/xcode/id497799835)
    * Install Xcode command-line tools (from an open terminal window): `xcode-select --install`
    * [Install homebrew](https://brew.sh)
    * [Install python via homebrew](http://docs.python-guide.org/en/latest/starting/install/osx).
    
## Install
`pip2 install --upgrade git+ssh://git@github.com/broadinstitute/HydrantFC.git`
## Optional Post-Installation steps
* Create a `.fissconfig` file in your `HOME` directory and edit it to set FireCloud defaults (see [FISS README](https://github.com/broadinstitute/fiss))
* Running `hydrant` for the first time will initialize a `.hydrant` directory under your `HOME` directory. The `hydrant.cfg` and `templates.py` files therein may be customized as seen fit (existing variable names in `templates.py` should not be changed).