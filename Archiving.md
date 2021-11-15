The long-standing GMS archiving commands have recently been updated to support compute1's archiving system.

# Prerequisites

These commands are designed to work on compute1 allocations on volumes created as described in [[GMS on compute1]].  For a volume and subdirectory, like `/storage1/fs1/example/Active/gmsroot`, this system will archive under `/storage1/fs1/example/Archive/gmsroot`.  This directory needs to already exist before getting started and the archive version of the volume must be mounted in `LSF_DOCKER_VOLUMES`, e.g.

```
LSF_DOCKER_VOLUMES="/storage1/fs1/example/Active:/storage1/fs1/example/Active /storage1/fs1/example/Archive:/storage1/fs1/example/Archive"
```

If you're not sure what subdirectory is used with your volume, try listing with:
```
genome disk volume list -f mount_path=/storage1/fs1/bolton/Active --show groups.subdirectory
```
In short the group subdirectory needs to exist under both the mount path and archive mount path:
```
$ genome disk volume list -f mount_path=/storage1/fs1/example/Active --show mount_path,archive_mount_path,groups.subdirectory
MOUNT_PATH                     ARCHIVE_MOUNT_PATH              GROUPS.SUBDIRECTORY
----------                     ------------------              -------------------
/storage1/fs1/example/Active   /storage1/fs1/example/Archive   gmsroot
```

# Archiving

The basic command for archiving is `genome disk allocation archive`.  There are a few ways to specify which allocations to archive.  If you know the IDs of the allocations you can specify them directly, for example:

### By Allocation ID
```
genome disk allocation archive 1234567890abcdef1234567890abcdef
genome disk allocation archive 1234567890abcdef1234567890abcdef 234567890abcdef1234567890abcdef1
```

### By "Owner" (Instrument Data, Build, etc.)
Alternatively, like other GMS commands, the allocations can be specified by one of their properties.  For example, if you know the IDs of the "owner" of the allocation (e.g., instrument data or build ID):

```
genome disk allocation archive owner_id=34567890abcdef1234567890abcdef12
genome disk allocation archive owner_id:34567890abcdef1234567890abcdef12/4567890abcdef1234567890abcdef123
```

### By Path
Last, you can also specify an allocation to archive by its path (or the path to any file or directory within said allocation):
```
genome disk allocation archive /storage1/fs1/example/Active/gmsroot/model_data/example
genome disk allocation archive /storage1/fs1/example/Active/gmsroot/model_data/example/subdir/some_file.txt
```

The files will be moved to the archive at the same path as they were in the active disk, so the last example path above would be moved to:
```
/storage1/fs1/example/Archive/gmsroot/model_data/example/subdir/some_file.txt
```

## Caveats

The `absolute_path` reported for the allocation will not change.  All allocations have an `absolute_path` and an `archive_path`, for instance:
```
$ genome disk allocation list -f id=fc9ee10805644c6eae86aed933a013c9 --show status,absolute_path,archive_path
STATUS   ABSOLUTE_PATH                                                                              ARCHIVE_PATH
------   -------------                                                                              ------------
active   /storage1/fs1/example/Active/gmsroot/model_data/process/c232df57ede94909ac4284df5fee1336   /storage1/fs1/example/Archive/gmsroot/model_data/process/c232df57ede94909ac4284df5fee1336
```
If the allocation is active, the data will be at the absolute path. If the allocation is archived, the data will be at the archive path instead.  The `absolute_path` is not updated when the allocation is archived in order to prevent pipelines from trying to use archived files when running.

# Unarchiving

Allocations can be unarchived with the same options for specifying as with archiving.

```
genome disk allocation unarchive --reason "showing an example by id" 1234567890abcdef1234567890abcdef
genome disk allocation unarchive 1234567890abcdef1234567890abcdef 234567890abcdef1234567890abcdef1
genome disk allocation unarchive --reason "showing an example by owner_id" owner_id=34567890abcdef1234567890abcdef12
genome disk allocation unarchive owner_id:34567890abcdef1234567890abcdef12/4567890abcdef1234567890abcdef123
genome disk allocation unarchive --reason "showing an example by path" /storage1/fs1/example/Active/gmsroot/model_data/example
genome disk allocation unarchive /storage1/fs1/example/Active/gmsroot/model_data/example/subdir/some_file.txt
```
Notice the paths here are still the path on the `Active` disk.

### `--reason`

There is additionally an optional `--reason` parameter that will record a note about why this data is being unarchived.  If not specified a default note will be used that indicates the time and the user who performed the unarchive.  This information is not used by any pipelines; it is mainly for tracking down problems or assisting with support requests about disk usage.  You can view the history (including some internal operations) for a given allocation like this:

```
$ ur list objects --subject-class Genome::Timeline::Event::Allocation -f object_id=fc9ee10805644c6eae86aed933a013c9 --show type,created_at,created_by,reason --order created_at
TYPE          CREATED_AT            CREATED_BY   REASON
----          ----------            ----------   ------
created       2021-10-13 17:23:36   tbmooney     initial creation
reallocated   2021-10-15 12:03:11   tbmooney     actual kb used: 15
archived      2021-11-04 13:27:43   tbmooney     archived
unarchived    2021-11-04 13:27:57   tbmooney     unarchived by tbmooney
```

If a custom reason is specified it will appear in place of the default reason listed.