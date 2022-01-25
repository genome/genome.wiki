To run a workflow on Google Cloud there are only two things to do. 
1. First-time setup for cloud resources
2. Change environment configuration in GMS to use those resources and the GCP runner

To perform first-time setup of cloud resources, following [this README](https://github.com/griffithlab/cloud-workflows/blob/main/gms/README.md). This requires you be logged in via `gcloud auth login` to an account with sufficient privileges to create these resources, so probably Owner or Editor role. 

For your GMS environment configuration, edit your .yaml to contain a block like the following
```
cwl_runner: cromwell_gcp
cromwell_gcp_project: PROJECT
cromwell_gcp_bucket: BUCKET
cromwell_gcp_service_account: SERVER_SERVICE_ACCOUNT
cromwell_gcp_server_memory_gb: 8
cromwell_gcp_subnetwork: SUBNET
```
where PROJECT, BUCKET, SUBNET, and SERVER_SERVICE_ACCOUNT are the names of the resources from step 1
`cromwell_gcp_server_memory_gb` is optional and defaults to 8GB but current implementation uses an in-memory store for GMS workflows. This has two important implications
1. your server will need more memory for larger workflows, so be mindful of increasing this value when needed
2. there is no persistent storage for a cache, so there is no cache for these runs (this will likely be implemented as an optional configuration later). Once the VM terminates the run isn't stored anymore.

Once your environment configuration yaml is modified, standard GMS interaction applies. Follow standard procedure for enabling an environment configuration