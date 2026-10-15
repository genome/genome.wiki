# Introduction

For WUSTL users of the Genome Modeling System (GMS), the first thing you must do after logging in to a virtual-workstation or compute client is launch a docker container using the appropriate image.

There are currently two environments to choose from:

1. Legacy - This environment will allow the execution of the Genome Modeling Tools, commands that rely on the old lucid environment, ex. feature-lists, reference sequences, etc. as well as legacy model types, ex. ReferenceAlignment, SingleSampleGenotype, SomaticVariation, SomaticValidation, RnaSeq, ClinSeq, etc.

2. Modern - This environment supports both Workflow Execution Services (WES) Toil and Cromwell. The only currently supported model type is CwlPipeline. However, there are germline, somatic, RNA-seq and more pipelines to choose from.

# Docker Image
| Label |  Updated | Latest Image |
| ----- | ------- | ------------ |
| Legacy | April 27th, 2021 | `ghcr.io/genome/genome_perl_environment:legacy` |
| compute1 | August 13th, 2026 | `ghcr.io/genome/genome_perl_environment:compute1-77` |
| compute2 | October 15th, 2026 | `ghcr.io/genome/genome_perl_environment:compute2-9` |
| compute0 (discontinued) | July 27th, 2021 | ~`registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute0-31`~ |

## Pulling the Image

If you haven't previously pulled WUSTL internal images from github, follow [[these instructions for logging into the repository|Pulling ghcr.io docker images]].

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
export PATH=$PATH:/storage3/fs1/bga/Active/gmsroot/gc2560/core/env/v2/bin
if [[ -f /gscmnt/gc2560/core/env/v2/bashrc ]]; then
  source /gscmnt/gc2560/core/env/v2/bashrc
fi
```

Notice that the source uses an old-style `/gscmnt` path--this is how the volume is mounted inside the GMS image when run with `gsub`.  It won't be visible at the `/storage3` path (which also helps prevent running nested `gsub`s).

**Note**: compute1 does not automatically mount your home directory, so this edit won't be seen inside the container unless you take steps to ensure it is available inside the image.  One approach is to add an additional line to your .bashrc:

```bash
export LSF_DOCKER_VOLUMES="$HOME:$HOME $LSF_DOCKER_VOLUMES"
```

## compute2 setup

Add this to your `.bashrc`:

```bash
export PATH=$PATH:/storage3/fs1/bga/Active/gmsroot/gc2560/core/env/compute2/bin
if [[ -f /gscmnt/gc2560/core/env/compute2/bashrc ]]; then
  source /gscmnt/gc2560/core/env/compute2/bashrc
fi
```