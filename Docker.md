# Introduction

For WUSTL users of the Genome Modeling System (GMS), the first thing you must do after logging in to a virtual-workstation or compute client is launch a docker container using the appropriate image.

There are currently two environments to choose from:

1. Legacy - This environment will allow the execution of the Genome Modeling Tools, commands that rely on the old lucid environment, ex. feature-lists, reference sequences, etc. as well as legacy model types, ex. ReferenceAlignment, SingleSampleGenotype, SomaticVariation, SomaticValidation, RnaSeq, ClinSeq, etc.

2. Modern - This environment supports both Workflow Execution Services (WES) Toil and Cromwell. The only currently supported model type is CwlPipeline. However, there are germline, somatic, RNA-seq and more pipelines to choose from.

# Docker Image
| Label | Cluster |  Updated | Latest Image |
| ----- | ------- | ------- | ------------ |
| Legacy | compute0 | August 4th, 2020 | `registry.gsc.wustl.edu/genome/genome_perl_environment` |
| Legacy | compute1 | August 4th, 2020 | `registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute1-legacy` |
| Modern | compute0 | May 12th, 2020 | `registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute0-24` |
| Modern | compute1 | September 23rd, 2020 | `registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute1-8` (hsqldb only--stick to version `compute1-3` for mysql) |

# gsub
