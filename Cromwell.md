Cromwell is one of the workflow engines that can be used in the GMS.  For an example of running with it, see the [[CWL Somatic Pipeline Walkthrough]].

## Building

Building the Cromwell JAR file requires `scala` and `sbt`.  There's an existing docker image, `hseeberger/scala-sbt`, that is suitable.  Some configuration is necessary for the build process, as the defaults do not work.  (`ivy` creates a directory named "`?`", which confuses `sbt`.  `coursier` points to a non-existent cache location.)
```bash
docker-interactive hseeberger/scala-sbt:8u141-jdk_2.12.3_0.13.16
COURSIER_CACHE=.coursier/cache sbt -Dsbt.global.base=.sbt -Dsbt.boot.directory=.sbt -Dsbt.ivy.home=.ivy2 assembly
```

To run centaur tests on the built JAR:
```bash
LSF_DOCKER_PRESERVE_ENVIRONMENT=false bsub -Is -q docker-interactive -M 16000000 -R 'select[mem>16000] rusage[mem=16000]' -a 'docker(registry.gsc.wustl.edu/tmooney/scala-sbt:8u141-jdk_2.12.3_0.13.16_v1)' /bin/bash -
/usr/bin/java -Dconfig.file=/gscmnt/gc2764/cad/tmooney/cromwell_test/cromwell.config -jar cromwell-38-b3ea353-SNAP.jar server > server.log 2>&1 &
COURSIER_CACHE=.coursier/cache sbt -Dconfig.fle=/gscmnt/gc2764/cad/tmooney/cromwell_test/cromwell.config -Dsbt.global.base=.sbt -Dsbt.boot.directory=.sbt -Dsbt.ivy.home=.ivy2 "centaur/it:testOnly"
```

## Running
### Local
The built jar can be used as-is to run local workflows.  Use -t cwl to run in CWL mode.  The results will be crated in the current directory.
```bash
gsub
/usr/bin/java -jar /opt/cromwell.jar run -t cwl -i /path/to/example.yaml /path/to/example.cwl
```
### LSF
To run with LSF requires a configuration file and setting some appropriate environment variables.  Here's an example config that is functional but not complete:
```hocon
include required(classpath("application"))
 
backend {
  default = "LSF"
  providers {
    LSF {
      actor-factory = "cromwell.backend.impl.sfs.config.ConfigBackendLifecycleActorFactory"
      config {
        runtime-attributes = """
        Int cpu = 1
        Int? memory_kb
        Int? memory_mb
        String? docker
        """
 
        submit = """
        bsub \
        -J ${job_name} \
        -cwd ${cwd} \
        -o ${out} \
        -e ${err} \
        -M ${memory_kb} \
        -n ${cpu} \
        -R "select[mem>${memory_mb}] rusage[mem=${memory_mb}] span[hosts=1]" \
        /bin/bash ${script}
        """
 
        submit-docker = """
        LSF_DOCKER_VOLUMES=${cwd}:${docker_cwd} \
        bsub \
        -J ${job_name} \
        -cwd ${cwd} \
        -o ${out} \
        -e ${err} \
        -a "docker(${docker})" \
        -q research-hpc \
        -M ${memory_kb} \
        -n ${cpu} \
        -R "select[mem>${memory_mb}] rusage[mem=${memory_mb}] span[hosts=1]" \
        /bin/bash ${script}
        """
 
        kill = "bkill ${job_id}"
        docker-kill = "bkill ${job_id}"
        check-alive = "bjobs -noheader -o stat ${job_id} | /bin/grep 'PEND\\|RUN'"
        job-id-regex = "Job <(\\d+)>.*"
      }
    }
  }
}
```
And then, to run with the configuration file:
```bash
gsub
/usr/bin/java -Dconfig.file=<cromwell.config> -jar /opt/cromwell.jar run -t cwl -i <workflow.yaml> <workflow.cwl>
```

## Connecting to the Database
For connecting to Cromwell's file-based database, the GMS has an HSQLDB SQL tool installed.  First, create a config file `$HOME/sqltool.rc` filling in the path to your cromwell database:
```
urlid debugging
url jdbc:hsqldb:file:/path/to/cromwell-db/cromwell-db
username SA
password
```
Then, you can connect to the cromwell database with:
```bash
/usr/bin/java -cp /opt/sqltool.jar:/opt/hsqldb.jar org.hsqldb.cmdline.SqlTool
\j debugging
```

## Troubleshooting

### Change Log Lock

A common error is:
```
Caused by: liquibase.exception.LockException: Could not acquire change log lock.  Currently locked by blade17-2-3.gsc.wustl.edu (172.17.0.18) since 2/28/19 11:13 AM
```

Cromwell "helpfully" tries to automatically upgrade the database whenever it starts up.  If it is killed or fails in the middle of this process it can leave the database locked.  

You'll see an entry corresponding to the error message in one of the lock tables, like:
```sql
> SELECT * FROM DATABASECHANGELOGLOCK;
+----+--------+---------------------+-----------------------------------------+
| ID | LOCKED | LOCKGRANTED         | LOCKEDBY                                |
+----+--------+---------------------+-----------------------------------------+
|  1 |       | 2019-02-28 11:13:34 | blade17-2-3.gsc.wustl.edu (172.17.0.18) |
+----+--------+---------------------+-----------------------------------------+
```
(Another possible table for locks is `SQLMETADATADATABASECHANGELOGLOCK`.)  Deleting this row will unlock the database for a new cromwell run to start.

```sql
DELETE FROM DATABASECHANGELOGLOCK WHERE ID = 1;
```
Depending on your settings you may also need to
```sql
COMMIT;
```