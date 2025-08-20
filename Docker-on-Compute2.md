# Official Documentation

RIS has a Confluence page for [using containers on Compute2](https://washu.atlassian.net/wiki/spaces/RUD/pages/1737392293/Using+Containers+on+Compute2).  However as of this writing, that page contains no information yet.

# Options for launching a docker container in Compute2

## A wrapper to emulate `bsub`

If you want to pretend nothing has changed, there's a module RIS created that adds a `bsub` command to your path.  It's really a shell script that translates the command into the appropriate command for SLURM.

### Example

```bash
ml ris lsf2slurm
LSF_DOCKER_VOLUMES="/storage2/fs1/example/Active:/storage2/fs1/example/Active" bsub -Is -M 2G -q general-cpu -a 'docker(ubuntu:latest)' /bin/bash -l
```

The new cluster affords some different features, so it's probably better to migrate to one of the below options in the long run.

## The pyxis plugin to slurm

SLURM on our cluster has a plugin, [pyxis](https://github.com/NVIDIA/pyxis), that allows jobs to be launched in containers.

### Example

```bash
srun --mem=2G -p general-cpu --container-image="ubuntu:latest" --container-mounts="/storage2/fs1/example/Active:/storage2/fs1/example/Active" --pty /bin/bash -l
```
### Notes

* For more on the basics of running SLURM commands, start with the RIS [Compute2 Quickstart](https://washu.atlassian.net/wiki/spaces/RUD/pages/1720615105/Compute2+Quickstart).
* Set the `ENROOT_CACHE_PATH` environment variable to control where docker images are stored locally.  Failing to do this may fill your home directory quickly.


## Apptainer

On compute2, you can also launch into a docker container without submitting a job. Similarly, you can submit a job first and then launch into a docker container after that job lands.

### Example

```bash
ml ris apptainer
apptainer exec --bind "/storage2/fs1/example/Active:/storage2/fs1/example/Active" "docker://ubuntu:latest" /bin/bash -l
```

### Notes
* Set the `APPTAINER_CACHEDIR` environment variable to control where docker images are stored locally.  Failing to do this may fill your home directory quickly.