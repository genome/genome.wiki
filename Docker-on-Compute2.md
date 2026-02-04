# Official Documentation

RIS has some Confluence pages for the ways of using containers on Compute2 listed on this page:
* [lsf2slurm](https://washu.atlassian.net/wiki/spaces/RUD/pages/2068840533/LSF+to+Slurm+Translator)
* [apptainer](https://washu.atlassian.net/wiki/spaces/RUD/pages/2276884485/C2+Apptainer)
* [pyxis](https://washu.atlassian.net/wiki/spaces/RUD/pages/2341994642/C2+Pyxis+Enroot+Running+Docker+Images)

# Options for launching a docker container in Compute2

* For any of these options, if you need to use an image from a private registry (such as the one here on github), instructions for logging into registries on compute2 have been added to the [[Pulling ghcr.io docker images]] page.

## lsf2slurm wrapper module to emulate `bsub`

If you want to pretend nothing has changed, there's a module RIS created that adds a `bsub` command to your path.  It's really a shell script that translates the command into the appropriate command for SLURM.

### Example

```bash
ml ris lsf2slurm
LSF_DOCKER_VOLUMES="/storage2/fs1/example/Active:/storage2/fs1/example/Active" bsub -Is -M 2G -q general-cpu -a 'docker(ubuntu:latest)' /bin/bash -l
```

The new cluster affords some different features, so it's probably better to migrate to one of the below options in the long run.

## slurm with pyxis plugin

SLURM on our cluster has a plugin, [pyxis](https://github.com/NVIDIA/pyxis), that allows jobs to be launched in containers.

### Example

```bash
srun --mem=2G -p general-cpu --container-image="ubuntu:latest" --container-mounts="/storage2/fs1/example/Active:/storage2/fs1/example/Active" --pty /bin/bash -l
```
### Notes

* For more on the basics of running SLURM commands, start with the RIS [Compute2 Quickstart](https://washu.atlassian.net/wiki/spaces/RUD/pages/1720615105/Compute2+Quickstart).
* Set the `ENROOT_CACHE_PATH` environment variable to control where docker images are stored locally.  Failing to do this may fill your home directory quickly.


## apptainer

On compute2, you can also launch into a docker container without submitting a job. Similarly, you can submit a job first and then launch into a docker container after that job lands.

### Example

```bash
ml ris apptainer
apptainer exec --bind "/storage2/fs1/example/Active:/storage2/fs1/example/Active" "docker://ubuntu:latest" /bin/bash -l
```

### Notes
* Set the `APPTAINER_CACHEDIR` environment variable to control where docker images are stored locally.  Failing to do this may fill your home directory quickly.

# Submitting jobs from within containers

On compute1, a directory containing `bsub` and associated commands was automatically mounted for use.  There is not currently an equivalent functionality, so slurm has to be included manually.  There is an official RIS [Using Slurm in Containers](https://washu.atlassian.net/wiki/spaces/RUD/pages/2145714313/Using+Slurm+in+Containers) page.  As of this writing, its directions are incomplete for getting this working.  There are a couple options.

## Borrow the module from the cluster

This is the "quick and dirty" option. If your docker container happens to have the applicable shared libraries in it, you may be able to directly run the SLURM commands from the already-compiled copy similar to the way it worked on compute1.

### Example

```bash
apptainer exec --bind "/var/lib/sss/pipes,/etc/passwd,/cm,/run/munge,/lib64/libmunge.so.2" --env "PATH=$PATH,SLURM_CONF=$SLURM_CONF" "docker://ubuntu:latest" /bin/bash
sinfo
```

### Notes

For full functionality you may still need certain modules to be installed within the Docker image, like `libnss-sss`.

## Compile SLURM into the docker image

This is the recommended best practice in the official RIS documentation.

### Dockerfile example

```Dockerfile
FROM ubuntu:20.04

RUN apt-get update \
    && apt-get install -y build-essential fakeroot devscripts equivs libmunge-dev libpmix-dev

RUN mkdir /opt/slurm \
    && cd /opt/slurm \
    && wget https://download.schedmd.com/slurm/slurm-23.02.5.tar.bz2 \
    && tar -xaf slurm*tar.bz2 \
    && cd slurm*/ \
    ### manual install for older versions
    && ./configure \
    && make install \
#    ### only available starting in slurm-23.11 -- can switch to this once RIS uses a newer version
#    && yes | mk-build-deps -i debian/control \
#    && debuild -b -uc -us \
#    && apt-get install -y /opt/slurm/slurm-smd_*.deb /opt/slurm/slurm-smd-client_*.deb \
    && cd / \
    && rm -rf /opt/slurm

RUN apt-get install -y git gcc make libcap2-bin libtool automake libmd-dev curl gawk jq squashfs-tools parallel
RUN git clone --recurse-submodules https://github.com/NVIDIA/enroot.git \
    && cd enroot \
    && make install

RUN git clone https://github.com/NVIDIA/pyxis.git \
    && cd pyxis \
    && make install

RUN mkdir -p /etc/slurm/plugstack.conf.d \
    && ln -s /usr/local/share/pyxis/pyxis.conf /etc/slurm/plugstack.conf.d/pyxis.conf \
    && echo "include /etc/slurm/plugstack.conf.d/*" > /etc/slurm/plugstack.conf
```

### Run example

This still requires some mounts to be included in order for the commands inside the container to communicate with the host.  If the above Dockerfile example is used, the SLURM configuration should be mounted to `/etc/slurm/slurm.conf` inside the container.

```bash
apptainer exec --bind "/var/lib/sss/pipes,/etc/passwd,/run/munge,/cm/shared/apps/slurm/var/etc/compute2/slurm.conf:/etc/slurm/slurm.conf" --env "SLURM_CONF=/etc/slurm/slurm.conf" "docker://ghcr.io/genome/genome_perl_environment:compute2-beta" /bin/bash -l
sinfo
```

## Or use a Module to avoid this issue

Compute2 allows for modules to be loaded with `ml` as seen in several of the above examples.  If you need to launch jobs from within another job such as with a workflow engine, that engine could be used as a module to avoid needing to create a custom docker image.  RIS does provide some prebuilt modules for things like nextflow, but in situations where reproducibility is important, it may be better to create your own module that you control (or stick to using a docker container using the above method). 