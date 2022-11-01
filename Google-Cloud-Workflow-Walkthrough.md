## Prerequisites

To use the Google Cloud functionality in the GMS, you'll need to first have both an appropriate setup on compute1/storage1 and to a project in GCP.
* For more details on getting setup on compute1, see [[GMS on compute1]].
* For more detail on getting setup on GCP, see [this README in the griffithlab/cloud-workflows repo](https://github.com/griffithlab/cloud-workflows/blob/main/gms/README.md).

## Setting up a Processing Profile

The GMS menu items are set up for running locally, so a non-menu item processing profile containing your WDL workflow will be required to run in GCP.  See the [[processing profile section of the custom pipeline walkthrough|Walkthrough: Setup an Analysis Project with a Custom CWL Pipeline#creating-a-processing-profile]] for more on creating one.

## Setting up the Analysis Project

This process should be the same as in the [[CWL Somatic Pipeline Walkthrough]] except that a custom model config will be needed instead of relying on one of the menu items.  Additionally, some GCP-specific environment configuration is required as mentioned on [[Running on Google Cloud]].  The project should use the `ad-hoc` environment.

## Building the Models

Since GCP permissions are specific to your user account, the automated runner can't launch builds on your behalf.  Therefore once models are created you'll need to run `genome model build start` on them manually.  Otherwise the process is the same as the CWL walkthrough--the GMS should handle staging your inputs to GCP, running the workflow, and copying the results back down to the build directory on storage1.