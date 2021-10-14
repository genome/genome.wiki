# Introduction

A processing profile defines the exact software versions and parameters used to process data. The same data reprocessed with the same processing profile, inputs, and model should produce identical builds (results).

## CWL Processing Profiles
A CWL processing profile primarily consists of a directory of CWL (or WDL) files defining the workflow to run and a `process_inputs.pl` script that takes the model inputs and outputs the input YAML in the expected format for said workflow.

```bash
 genome processing-profile create cwl-pipeline --name=? --cwl-directory=?
    --main-workflow-file=? --primary-docker-image=? [--short-pipeline-name=?]
```
* **--name** - A human-readable description. For official processing profiles, this frequently looks something like "Apr 2020 Germline Exome".
* **--cwl-directory** - The directory containing the CWL files for the pipeline (as well as the `process_inputs.pl` file).  Do not include extraneous files in this directory as they will get copied into the processing profile.
* **--main-workflow-file** - Relative path to the top-level workflow file inside the CWL directory.
* **--primary-docker-image** - This is the docker image to use for any workflow steps that do not themselves specify a docker image.  If you don't know what to pick here, the latest GMS image specified in [[Docker]] is a good choice.
* **--short-pipeline-name** - This will be appended to all model names using this processing profile by default, so if "germline" is used you'd end up with a model like "sample-name.cwl.germline".

### Input Processing

The input YAML for the pipeline is created by the `process_inputs.pl` script.  This Perl script should write a file named `inputs.yaml` in the build directory.  There is an input processor class to help with inputs. Here's an example `process_inputs.pl` file:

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

{
    package InputProcessor;
    class InputProcessor {
        is => 'Genome::Model::Build::CwlPipeline::InputProcessor',
        has_simple_input => [
            example_text => { input_type => 'Text' },
            example_file => { input_type => 'File' },
            example_number => { input_type => 'Number' },
        ],
    };
}

my @build_inputs = $build->inputs;
my $input_processor = InputProcessor->get($build->id);

my $cwl_inputs = $input_processor->simple_inputs;

my ($ref, @extra) = grep { $_->name eq 'reference_build' } @build_inputs;
if (@extra) {
    die 'multiple inputs found for reference';
}

my $ref_build = $ref->value_class_name->get($ref->value_id)
    or die 'no reference found for input';
$cwl_inputs->{reference} = $ref_build->full_consensus_path('fa');

$cwl_inputs->{something_true} = $JSON::PP::true;
$cwl_inputs->{something_false} = $JSON::PP::false;

my $yaml = File::Spec->join($build->data_directory, 'inputs.yaml');
YAML::XS::DumpFile($yaml, $cwl_inputs);
```

When the model input name and value matches exactly what the CWL input should be, the input processor can be used.  This script also includes an example of when the input isn't the same--in this case a reference build is the input and we're finding the FASTA to pass along as the CWL input.

A caveat about boolean values: since Perl doesn't have a native boolean type you'll need to use the variables shown in the example above for the `something_true` and `something_false` inputs in order for them to be added to the YAML correctly.  Be sure these lines are right after the `use YAML::XS;` at the top:
```perl
use JSON::PP;
local $YAML::XS::Boolean = "JSON::PP";
```


## Legacy Processing Profiles
These primarily include version numbers, parameters, and specifications for tools that are coded into the pipelines.  Although we no longer create these, the old processing profiles still exist as part of the record of what was previously run.