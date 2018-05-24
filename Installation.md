# Installation Steps
## Prerequisites
* [Install Google Cloud SDK](https://cloud.google.com/sdk/downloads#interactive)
* [Install Docker](https://www.docker.com/community-edition#/download)
* [Python 2/3](https://www.python.org/downloads)
* Setup application credentials (required to authenticate with FireCloud and gcr.io):  
`gcloud auth application-default login`
## Install
`pip install --upgrade git+ssh://git@github.com/broadinstitute/HydrantFC.git`
## Optional Post-Installation steps
* Create a `.fissconfig` file in your `HOME` directory and edit it to set FireCloud defaults (see [FISS README](https://github.com/broadinstitute/fiss))
* Running `hydrant` for the first time will initialize a `.hydrant` directory under your `HOME` directory. The `hydrant.cfg` and `templates.py` files therein may be customized as seen fit (existing variable names in `templates.py` should not be changed).
### To use a gcr.io docker registry 
Presently the implementation defaults to using a DockerHub container registry with standard authentication (e.g. docker.io, quay.io).  If you wish to enable use of the Google Container Registry, then configure docker to use `gcloud` as a credential helper:

`gcloud auth configure-docker`