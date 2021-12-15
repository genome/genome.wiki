This is a walkthrough for setting up an [[Analysis Project]] to run a new, custom CWL pipeline.  For an example walkthrough on how to use an existing official menu item, see instead the [[CWL Somatic Pipeline Walkthrough]].  This walkthrough will follow the case of using the compute1 cluster--some hints on that can be found [[here|GMS on compute1]].

# Creating a Processing Profile

A processing profile is the way to register a CWL workflow with the GMS.  For more details on processing profiles, see [[here|Processing Profile]].

## Preparing a directory

The GMS expects the CWL code for a workflow to be self-contained within a directory.  It will `rsync` this to the "core" disk as part of the processing profile creation.  This directory can generally be organized however you wish.  As an example, the `definitions` directory of the [analysis-workflows repo](https://github.com/genome/analysis-workflows) is commonly used for this.  For this walkthrough we're using a simple CWL workflow and tool:

`md5sum.cwl`:
```cwl
#!/usr/bin/env cwl-runner

cwlVersion: v1.2
class: CommandLineTool
baseCommand: ["md5sum"]
stdout: "$(inputs.file.basename).md5"
requirements:
    - class: DockerRequirement
      dockerPull: ubuntu/bionic
inputs:
    file:
        type: File
        inputBinding:
            position: 1
outputs:
    md5sum_file:
        type: stdout
```

`workflow.cwl`:
```cwl
#!/usr/bin/env cwl-runner

cwlVersion: v1.2
class: Workflow
inputs:
    file:
        type: File
    skip:
        type: boolean
requirements:
    - class: InlineJavascriptRequirement
steps:
    md5sum:
        run: md5sum.cwl
        in:
            file: file
            skip: skip
        when: $(inputs.skip == false)
        out: [md5sum_file]

outputs:
    result:
        type: File?
        outputSource: md5sum/md5sum_file
```

### `process_inputs.pl`

At the top level of the chosen directory containing the CWL files, there must also be a `process_inputs.pl`.  This file is used to convert the inputs of the model to YAML.  For more details on how to create this file, see [[this page|Processing Profile]]. Here's one to use for our simple workflow:

```perl
#!/usr/bin/env genome-perl

use strict;
use warnings;

use above 'Genome';

use File::Spec;
use YAML::XS;

use JSON::PP;
local $YAML::XS::Boolean = "JSON::PP";

my $build_id = $ARGV[0]
    or die 'no build id';

my $build = Genome::Model::Build->get($build_id)
    or die 'no build for id';

my @build_inputs = $build->inputs;

my ($instdata_input) = grep { $_->name eq 'instrument_data' } @build_inputs;
my $instdata = $instdata->value_class_name->get($instdata->value_id);

my $bam_path = $instdata->bam_path
    or die 'This pipeline requires BAMs.';

my ($skip_input) = grep { $_->name eq 'skip_run' } @build_inputs;
my $skip = $skip_input->value_id;

my $cwl_inputs = {
    file => {class => 'File', path => $bam_path},
    skip => $skip? $JSON::PP::true : $JSON::PP::false,
};

my $yaml = File::Spec->join($build->data_directory, 'inputs.yaml');
YAML::XS::DumpFile($yaml, $cwl_inputs);
```

## `genome processing-profile-create cwl-pipeline`
Once we have our directory of CWL and the `process_inputs.pl`, we can register the new workflow in the GMS.  The command to use is:

```bash
genome processing-profile create cwl-pipeline \
  --name "Example Custom CWL Pipeline for Walkthrough -- $USER" \
  --cwl-directory /path/to/cwl \
  --main-workflow-file workflow.cwl \
  --primary-docker-image 'docker(ubuntu:bionic)' \
  --short-pipeline-name 'md5sum-demo'
```
The `--primary-docker-image` parameter is required, but this value won't be used since our CWL specifies a docker image to use in the `CommandLineTool` itself.  The primary docker image is only used for CWL steps that do not specify one.



| ⚠️ | Due to access restrictions on storage1, it is not yet possible to run this command directly from compute1.  A new change to support this is coming soon; in the meantime compute0 access (or assistance from someone who has it) is required. |
| --- | --- |

# Creating the Analysis Project

Similar to the [[somatic walkthrough|CWL Somatic Pipeline Walkthrough]], we'll need to create an Analysis Project and add configuration to it.

## `genome analysis-project create`

To create the Analysis Project:

```bash
genome analysis-project create \
  --environment ad-hoc \
  --no-config \
  "Example AnP for Custom Pipeline Walkthrough - $USER"
```

The `--no-config` option is used since we're going to be adding our own custom configuration instead of choosing one of the existing menu items.

## Adding configuration files

Let's use two configurations for this AnP.  We'll need the processing profile ID from the previous section to use as a value here.  The "unique_id" input here exists only to make sure that each instrument data is assigned to its own model since our workflow only handles one file at a time.

```yaml
rules:
  sequencing_platform: solexa
models:
  'Genome::Model::CwlPipeline':
    - processing_profile_id: 01234567890abcdef01234567890abcdef
      input_data:
         skip_run: 0
      instrument_data_properties:
         subject: sample
         input_data:
           unique_id: id
    - processing_profile_id: 01234567890abcdef01234567890abcdef
      input_data:
         skip_run: 1
      instrument_data_properties:
         subject: sample
         input_data:
           unique_id: id
```

For more details on configuration files, see [[the config file section of the Analysis Project page|Analysis Project#config-file]].

### `genome analysis-project add-config-file`

Now we'll add the configuration we made to the AnP:

```bash
genome analysis-project add-config-file \
  "Example AnP for Custom Pipeline Walkthrough - $USER" \
  config.yaml
```

## Adding the environment file

All AnPs require an environment file to indicate where to run, so here's one for this:

```yaml
disk_group_models: "example_lab_gms"
disk_group_alignments: "example_lab_gms"
disk_group_scratch: "example_lab_scratch"
lsb_sub_additional: "docker(registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:VERSION)"
cwl_runner: "toil 5.5.0"
workflow_builder_backend: simple
lsf_user_group: "compute-example_lab"
```
Notice this specifies to use toil as the CWL runner.  Cromwell only supports CWL 1.0, so we use a different runner here for the CWL 1.2 feature (conditional execution) that we're using.  One caveat of our toil runner is that any docker image we use for a container must have be recent enough to support running python3 (`glibc` must be at least version 2.16, for example).  Python need not be installed in the container--an install in the GMS core volume will be used.

### `genome analysis-project add-environment-file`

Like with the model config, the environment file must also be added to the Analysis Project:

```bash
genome analysis-project add-environment-file \
  "Example AnP for Custom Pipeline Walkthrough - $USER" \
  environment.yaml
```

## Assigning Instrument Data

### `genome analysis-project add-instrument-data`

Let's add some instrument data to this project:

```bash
genome analysis-project add-instrument-data \
  "Example AnP for Custom Pipeline Walkthrough - $USER" \
  2895499223 2895499237 2895499331 2895499399
```

# Launch the analysis

## Release the project

Once everything is set up, we run `genome analysis-project release` and the analysis gets underway!  Monitoring the progress is the same as in [[this section of the Somatic Walkthrough|CWL Somatic Pipeline Walkthrough#monitoring-progress]], except in this case we're looking for builds to either have a single md5sum file or no file at all.