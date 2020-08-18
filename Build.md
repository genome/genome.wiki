# Introduction

Once a model is defined, it is built. Each attempt to build a model launches a workflow on the compute cluster, and adds a record of that build to the database for the model in question to track processing.

A model may be built multiple times. This occurs typically when new instrument data are assigned (Figure 3C), a new reference sequence becomes available, or new gene annotations are published and imported into the GMS. It also occurs when processing errors cause a build to fail. A complete build of a model represents a collection of results of the processing specified by the model (e.g. somatic variants discovered in a tumor). The disk space allocated for the build contains VCF files for variants, BAM files for alignments, and a variety of other reports and images. At a logical level, the bundle of data produced during the build process can be interrogated by build ID to query the state of the genome in question. The resulting model can subsequently be used as an input to further models. In this case, each build of the downstream model records the current build of the up-stream model as an input (Figure 3D). Because builds are conceptually immutable, every data product in the GMS can be traced back to original sequencing instrument data, and can be reproduced reliably.

TODO: Insert GMS_FIGURE3

# Tutorials

## Queuing a Replacement Build for a Model

Often it is the case in a large analysis system with many distributed hosts, that network and disk accessibility errors can occur.  Many times the first troubleshooting step for a Failed build is to simply launch a replacement build for that particular model.  The following command is the best way to do so while also documenting the reason for a new build:

```
genome model build queue $YOUR_MODEL_ID --reason='$YOUR_REASON_FOR_REBULDING'
```
