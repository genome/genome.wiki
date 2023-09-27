# Introduction

For WUSTL users of the Genome Modeling System (GMS), the first thing you must do after logging in to a virtual-workstation or compute client is launch a docker container using the appropriate image.

There are currently two environments to choose from:

1. Legacy - This environment will allow the execution of the Genome Modeling Tools, commands that rely on the old lucid environment, ex. feature-lists, reference sequences, etc. as well as legacy model types, ex. ReferenceAlignment, SingleSampleGenotype, SomaticVariation, SomaticValidation, RnaSeq, ClinSeq, etc.

2. Modern - This environment supports both Workflow Execution Services (WES) Toil and Cromwell. The only currently supported model type is CwlPipeline. However, there are germline, somatic, RNA-seq and more pipelines to choose from.

# Docker Image
| Label |  Updated | Latest Image |
| ----- | ------- | ------------ |
| Legacy | April 27th, 2021 | `ghcr.io/genome/genome_perl_environment:legacy` |
| Modern | April 27th, 2023 | `ghcr.io/genome/genome_perl_environment:compute1-58` |
| compute0 (discontinued) | July 27th, 2021 | ~`registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute0-31`~ |

## Pulling the Image

To pull images from the `ghcr.io` registry, you'll need to have a github account that is a member of any Github Organization linked to the WUSTL enterprise.  You can check if you are authorized by trying to visit the [`genome_perl_environment` package page](https://github.com/orgs/genome/packages/container/package/genome_perl_environment).

To log into the docker registry with this account, you'll first need a [personal access token](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic) and then to [authorize it](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on).  Then this PAT can be used as the password for the `docker login` command.  The short version:

1) Visit [this page](https://github.com/settings/tokens) and Generate a new classic token.
2) Be sure to select the `write:packages` scope while creating the token.
3) Copy down the token to use below.
4) Choose "Configure SSO" and authorize the token an organization in the WUSTL enterprise to which you belong.

On compute1, there is a [special process for logging in via LSF](https://docs.ris.wustl.edu/doc/compute/recipes/docker-on-compute.html#log-into-public-or-private-registry).  Be sure your home directory is mounted during this process.

The short version:
Run this, filling in your LSF group name in place of `${group_name}`. It will prompt for your github username. The password should be the token you copied down in step three above.

```bash
LSB_DOCKER_LOGIN_ONLY=1 \
  LSB_DOCKER_LOGIN_SERVER=ghcr.io \
  bsub -G ${group_name} -q general-interactive -Is -a 'docker_build' -- .
```

This should only need to be done once until the token expires.

# gsub

The GMS requires certain env variables to be set for the respective docker image used.  The gsub wrapper command is designed to handle the details of loading an appropriate environment

`gsub -h` ("help" option will present various parameters)

## compute0 setup

Add this to your `.bashrc`:

```bash
#these are for GMS images
PATH=$PATH:/gscmnt/gc2560/core/env/v1/bin
source /gscmnt/gc2560/core/env/v1/bashrc
```
Note that on compute0, by default `/gsc/bin` may appear in your `PATH` before `/usr/bin`.  This can lead to weird errors in the "modern" images because software in `/gsc/bin` was compiled for a very old version of Ubuntu.  If you see errors about missing executables or linked libraries you may wish to modify your `PATH` to put `/usr/bin` first or only include `/gsc/bin` in the legacy image.


## compute1 setup

Add this to your `.bashrc`:

```bash
export PATH=$PATH:/storage1/fs1/bga/Active/gmsroot/gc2560/core/env/v2/bin
if [[ -f /gscmnt/gc2560/core/env/v2/bashrc ]]; then
  source /gscmnt/gc2560/core/env/v2/bashrc
fi
```

Notice that the source uses an old-style `/gscmnt` path--this is how the volume is mounted inside the GMS image when run with `gsub`.  It won't be visible at the `/storage1` path (which also helps prevent running nested `gsub`s).

**Note**: compute1 does not automatically mount your home directory, so this edit won't be seen inside the container unless you take steps to ensure it is available inside the image.  One approach is to add an additional line to your .bashrc:

```bash
export LSF_DOCKER_VOLUMES="$HOME:$HOME $LSF_DOCKER_VOLUMES"
```