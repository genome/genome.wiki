# Prerequisites

All of this assumes you already have access to compute1 and some space in storage1 from RIS.  If that's not true, start with the RIS [User Manual](https://docs.ris.wustl.edu/) for getting set up with compute and storage access before using this guide.

## Running Commands (Listers, etc.)

For work in compute1, use the [[GMS - Docker Image - gsub | Docker]].  If the goal is to run listers and other database introspection commands, this is all you need!

## Generating new Data Products

You'll need to have the appropriate disk group(s) and volume(s) added to the database in order to use storage1 and scratch1 space for GMS use.  Typically this will include at least one proper storage space and one scratch volume using the corresponding space in scratch1.  (The rest of this section assumes setting up a new empty GMS disk space, but migrating an existing volume from storage0 might satisfy the storage prerequisites.)

### Preparing a Storage1 Space

The GMS will need a directory within your storage1 space in which to write results.  Commonly this is named gmsroot, but any valid directory name is acceptable.  It is recommended that this be a "project" directory with permission granted to the mgi-svc-bga-run user via the RIS-managed ACLs.  This will let the BGA team see the GMS-generated directory for help with debugging and also allow for automated processing in the future.  (Alternatively that user could be granted access to the entire storage1 volume or, if automated building or debugging help is not desired, this grant of permissions could be skipped altogether.)

### Creating GMS Disk Groups

There are three pieces of information necessary to create a new group: name, the desired subdirectory for GMS data, and the AD/Unix group that owns the space. 

* A name for the group. It is recommended to use the name example_gms to correspond to /storage1/fs1/example so long as this doesn't conflict with any existing storage0 disk groups.  Additionally there should be a second group, example_scratch, that will point the corresponding /scratch1/fs1/example space.  (The scratch space is strongly recommended to avoid dealing with the cache layer while builds are running.)
* A subdirectory. The most common subdirectory name is `gmsroot`, but another name is acceptable if preferred.
* The name of the group that controls the disk space.  For storage1 space, this is generally named like `storage-GROUP`.  For scratch1 space, this is generally named like `compute-GROUP`.  Running the `mmgetacl` command on the top level of the space can help provide a clue which group owns a given space.

Once the necessary information has been gathered, the command to create a disk group is:

```bash
genome disk group create --name [name] --subdirectory [path] --unix-group [group-name]
```

This command must be run from a location where the Unix group in question is visible (e.g., via `getent group [group-name]`).  There is no command for correcting mistakes in group creation, so double-check the values before running!  Corrections or revisions must be undertaken using Perl code directly.

### Creating GMS Disk Volumes

Once disk groups exist in the GMS database similarly volumes must be created.  For this, the required info is:
* The mount path.  This is the absolute path to the storage allocation, like `/storage1/fs1/example/Active`, that contains the subdirectory defined for the group. Do not include any trailing slashes.
* The size of the disk (in kilobytes).  This is a logical limit to help prevent the GMS from continuing to launch new tasks when the disk is close to full.  For scratch1, this is often set to `297963356160`.  For storage1, use a value less than or equal to the total reserved size of the space.  (For example, if using the free 5TB tier, convert to kilobytes by multiplying by 1024 thrice yielding `5368709120`.)
* A hostname.  For storage1 and scratch1 spaces, use `storage1.ris.wustl.edu`.
* The physical path.  This usually matches the mount path.  It may be impossible to choose a correct value for this if the mount path has lots of extra layers of directories (like `/storage1/fs1/example/Active/extra/extra/extra`) in it.
* The disk group.  The name of an existing disk group on storage1.

The command that takes this information is:
```perl
genome disk volume create --mount-path [path] --total-kb [size] --hostname [server] --physical-path [path] --disk-group [group]
```

This command must be run from a location with the volume mounted (e.g., via the `-v` option to `gsub`).  As with the group create command above, double-check the values because there is no undo or edit command!  Corrections or revisions must be undertaken using Perl code directly.

# Setting up the Analysis Project

## Creating the Project

Create the project from a GMS image on compute1.  To make use of the automated build processing, you can use `--environment prod-builder` as with compute0.  If run from compute1, this will set the Analysis Project to use the `mgi-svc-bga-run` user.  (For this to work, that user will need to be granted access to your compute group as well as the disk group listed in the project configuration.)  If you plan to launch builds manually, choose `--environment ad-hoc` instead.

## Adding Configuration

If you have access, the most straightforward way to add configuration is from compute0 for now.  The core GMS disk in storage1 is locked down, so there won't be permissions to store the files directly. During the transition period we must perform regular synchronization between the two clusters, so it's better if only one of them changes!  If you only have compute1 access, then a workaround is to set the `XGENOME_DISK_GROUP_REFERENCES` environment variable to your storage1 space before adding the configuration.  If `mgi-svc-bga-run` has access to your storage space, we can then move it from there to the core disk in the future.  (A similar trick can be employed if new processing profiles are to be created.)

### Example Environment Configuration

There are some additional environment fields necessary on compute1.  A configuration might look something like:

```yaml
disk_group_models: "example_gms"
disk_group_alignments: "example_gms"
lsb_sub_additional: "docker0(registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute1-10)"
cwl_runner: cromwell
cromwell_server: "hsqldb:tmp"
workflow_builder_backend: simple
disk_group_scratch: example_scratch
lsf_user_group: compute-example
```

The notable new entries are the disk_group_scratch and lsf_user_group.  The user group must be set to a compute group to which the person running builds belongs.  (This is equivalent to the -G option in LSF.)  For the latest docker image to use, see [[GMS - Docker Image - gsub | Docker]].

Additionally you likely want to set a job group, which works similarly to compute0.  The GMS will put jobs into subgroups (as in compute0). If this is in your config:

```yaml
lsf_job_group: /example/gms
```

Then these job groups will be used (where $USER is whoever launched the build):
- /example/gms/$USER/process - for the cromwell process
- /example/gms/$USER/workers - for workflow steps to execute


To avoid deadlocks, be careful when setting job group limits, so that it isn't possible for the "process" group to occupy all of the slots.  For more info on job groups, see the [RIS LSF documentation](https://docs.ris.wustl.edu/doc/compute/recipes/job-execution-examples.html#job-groups).

### Call Caching Support

Newer versions of Cromwell have better call caching mechanisms.  There is a special configuration setup you can try to take advantage of this.

```yaml
lsb_sub_additional: "docker0(registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:compute1-10)"
cromwell_call_caching: 1
cromwell_server: "hsqldb:tmp"
```

The key addition is the new `cromwell_call_caching: 1` in the configuration.  Be sure you're using a `hsqldb` setting fro `cromwell_server` in order for this to work.

This call caching will be on a per-build basis. If a build fails, you can try to pick up from where it left off by using `genome model cwl-pipeline restart`.  However results will not be used in any other builds.

### Compute Condo

By default, the GMS will send all jobs to the `general` queue on compute1.  If you have a compute condo and want to take advantage of it, add these two items to your environment config file:

```yaml
lsf_queue_build_worker: "general"
lsf_queue_build_worker_alt: "general"
```

Replace `general` with the desired queue for your compute condo.

# Instrument Data Processing and Model Creation

## Migrating the Instrument Data

The GMS LIMS Synchronization attempts to pull instrument data files from LIMS into the project disk.  This process has been updated to support compute1 for new instrument data so long as the `mgi-svc-bga-run` user has been granted access to the project disk.  Once an allocation exists for each instrument data, the CQID process (described in the next section) will commence. If appropriate access has not been granted, or instrument data already on compute0 needs to be moved to compute1, please see the below options.  (N.B. It won't be possible to operate on instrument data in both compute0 and compute1 simultaneously--each instrument data must have one allocation.)  There are a few possible strategies for getting instrument data to compute1.

### From an Existing storage0 Project Disk

#### Using the GMS to move the data
If the data was already imported into the GMS, then the allocation needs to be transferred to a storage1 location before its use.  The `genome disk allocation transfer` command can be used for this purpose.  It relies on setting up an SSH server following these RIS directions: [Copying Data Between Compute Clusters](https://docs.ris.wustl.edu/doc/compute/recipes/data-between-computes.html).  The command will take care of performing the move to the other cluster and updating the necessary database records in the GMS.

#### Manually moving the data
If data is manually moved to storage1, the disk allocation and (if applicable) bam_path property will need to be updated.  For the disk allocation, the mount_path, disk_group_name, and group_subdirectory are the most likely values to change.  (The subdirectory should match the value in the disk group and the mount path should match the value in the disk volume.  Check the resulting absolute_path to make sure it matches where the data now resides.)

### Directly from LIMS

#### Using the GMS to move the data
If you have permissions to see the files in the original LIMS locations, it's possible to use the `import-data-from-lims` command to pull the data directly to storage1. (The above-noted RIS instructions should be used to set up the SSH server.)

#### Manually moving the data
If instead the data are manually copied to a storage1 location, the GMS will need to be informed about the location. Use a directory named instrument_data/$ID within the designated GMS space you previously created where $ID is the ID of the instrument data entity.  Then run a command like this one:

```bash
genome disk allocation import \
  --owner-class-name Genome::InstrumentData::Solexa \               #can check for the correct value with `genome instrument-data list --filter id=$ID --show id,class`
  --owner-id 0 \                                                    #the ID of the particular instrument data
  --path /storage1/fs1/example/Active/gmsroot/instrument_data/0 \   #path to the directory on storage1
  --volume-prefix /storage1/fs1/example                             #this should be the path up to (but not including) the last directory above the subdirectory for the disk group
```
If the instrument data includes a BAM file, additionally run `genome instrument-data solexa update bam-path`.

(For older data that already had a bam_path pointing to the LIMS location, this update command will not work.  In this specific circumstance this command should update the bam_path: `genome disk allocation list -f owner_id=INSTRUMENT_DATA_ID --show _update_owner_for_move`.  If there is an existing storage0 allocation, it should be transferred instead of using this import process.)

## Automated Processing (CQID)

Until there is a way to run Jenkins or cron tasks in compute1, this continues to happen in compute0 via genome-ci.gsc.wustl.edu.  If menu items were used, they will be "concretized" here on the storage0 side and a future synchronization will bring them to storage1.
## Doomed Builds (BQM)

After CQID runs, it will automatically queue builds for any models it interacted with.  If `--environment prod-builder` was used when creating the project, the system will launch builds for you as the `mgi-svc-bga-run` user.  If `--environment ad-hoc` was used, the system will try to launch builds, but it will fail to do so.  (The compute1 system does not allow us to act as other users, so it cannot launch the build jobs on your behalf.  It may produce unstartable builds that you will have to abandon manually.)

# Running Builds

Before starting builds, ensure that the AnP configuration has been synchronized to storage1--especially the environment file.  There is an automated process in place to perform this synchronization, so this is a double-check to make sure you're ready to proceed.

## Setting up your Environment

Since compute1 does not mount any volumes by default, you will need to ensure you specify to mount your home directory as well as any compute1 allocations specified in the project configuration.  (The gsub command will handle mounting the core GMS data (such as reference sequences) for you.)  These mounts should match the physical path in the GMS disk volumes.  Mounts can be specified either via LSF_DOCKER_VOLUMES or the -v option to gsub.  (See [Docker Wrapper Environment Variables](https://docs.ris.wustl.edu/doc/compute/recipes/docker-wrapper-env-vars.html) in the RIS User Manual for more on how to specify mounts.)

For a quick way to determine which mounts the system thinks it'll need for your Analysis Project, you can use `genome analysis-project possible-volumes`.  Once you get the list, you can start a new `gsub` session with these mounts added.

## Dealing with Known Issues

For now, builds must be run using LSF's "docker0" wrapper instead of the newer default "docker1".  (You may have noticed the use of "docker0" in the AnP configuration above.)  To make this change in the Cromwell configuration requires a tweak to the GMS code.  (Specifically, [this line of Run.pm](https://github.com/genome/genome/blob/f6262bd94b2dad39d2580b39b94a8283ac744387/lib/perl/Genome/Model/CwlPipeline/Command/Run.pm#L294) must be updated to say docker0 instead of docker.)  This tweak is in the current snapshot on compute1, but be sure to include it in your configuration!

## Starting a Build

If you're using the `mgi-svc-bga-run` user, this will happen automatically!  To manually launch a build as yourself:
First launch a gsub image with the relevant mounts as mentioned above.  From within the gsub image, first `cd` into the lib/perl directory of the GMS snapshot you wish to use.  For the current production snapshot, use `/gsc/scripts/opt/genome/current/pipeline/lib/perl`.  Then `genome model build start` should be all you need.  The command will accept a build ID, model, or even an analysis project to start a build for everything at once.