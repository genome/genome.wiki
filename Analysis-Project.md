An Analysis Project (often abbreviated AnP) is a plan for automated data processing that defines model inputs and processing profiles for one or more analysis pipelines.  When instrument data is assigned to the AnP and it is released, then automated systems in the GMS will carry out that plan to create models and, if configured, start builds for those models.

# Menu Item

The simplest configuration for an Analysis Project is to choose from one or more of the pre-made menu items for analysis.  By default, when an AnP is created it will prompt to choose menu items to assign to use.  The current menu items that are given as choices can separately be listed with `genome config analysis-menu item list --filter status=active`, and a menu item can be added to an AnP with `genome analysis-project add-menu-item`.

# Config File

The pre-made menu items each contain one config file.  If none of those are suitable for the desired analysis, a custom config file can be added to the Analysis Project instead.  The `genome analysis-project add-config-file` command is used for this.  A config file is a YAML file with two sections: `rules` and `models`.

Here is an example config file:

```YAML
rules:
  sequencing_platform: solexa
  taxon->species_latin_name: Homo sapiens
  'library->is_rna': 0
  is_capture: 1
models:
  'Genome::Model::CwlPipeline':
    processing_profile_id: '09a26320630f447d8d8c004a9f97a7f0'
    input_data:
        reference_build: '21f22873ebe0486c8e6f69c15435aa96'
        dbsnp_vcf: '/path/to/dbsnp.vcf.gz'
        picard_metric_accumulation_level: 'LIBRARY'
    instrument_data_properties:
        subject: sample
```

## Rules section
The rules section defines which instrument data in the project the given configuration applies to.  These rules can check the values of any instrument data property in the database.  (Notably they rely on the metadata for imported data being set up properly to function.)

Some common rules that can be used:

| Property | Common Values | Description |
|---|---|---|
| sequencing_platform | solexa, affymetrix, infinium | what kind of instrument data to process -- "solexa" is used for illumina sequencers |
| taxon->species_latin_name | "Homo sapiens", "Mus musculus" | species from the taxon entity associated with the instrument data (see also `genome taxon list`) |
| library->is_rna | 0 or 1 | boolean flag on whether or not the library is RNA data |
| library->transcript_strand | unstranded, firststrand, secondstrand | for RNA data, which transcript strand was used |
| library->is_bisulifte_converted | 0 or 1 | boolean flag on whether the data was bisulfite converted for methylation analysis |

There are many other rules possible, including several related to 10x sequencing (e.g., `library->is_10x_atac`).  If you can list a property with `genome instrument-data list`'s `--show` option, there is typically a way to include it in a rule here.

## Models section

The other section defines what model(s) to create for any data that matches the rules.  This starts with the class of model to create.  For all modern pipelines this is `Genome::Model::CwlPipeline`.  Below that can be one or more sets of input properties for a model.  (If there is more than one, use a YAML array for each entry.)  A model must have a `processing_profile_id` and a `subject` defined.  Processing profiles can be listed with `genome processing-profile list cwl-pipeline`.  Subjects must be a `Genome::Subject` entity--a sample, individual, population-group, or taxon.  There are `genome` listers for each of these as well.  A sample is the most common choice, but other choices are necessary to combine data from multiple samples into a single model.  The system will automatically group instrument data together based on this choice.

Beyond that, what inputs to include depends on the pipeline specified by the `processing_profile_id`.  The `input_data` section is for key-value pairs that will be added as model inputs.  There is a special section marked `instrument_data_properties`.  Things listed here will not be passed verbatim but will instead use the values from instrument data properties, evaluated in the same way as the rules were.  For example:
```YAML
'Genome::Model::CwlPipeline':
  ...
  input_data:
    fixed_value: "something"
  instrument_data_properties:
    input_data:
      lookup_value: target_region_set_name
```
In this example the model will get two inputs, one called `fixed_value` set to `something`, and one called `lookup_value` whose value will be whatever `target_region_set_name` is set on the instrument data.

### Per-Library or other more specific models 

The `instrument_data_properties` section will also be used to split instrument data into different models, so in the above example if you have data for the same sample but with different `target_region_set_name`s, it would be split into different models instead of combined as it otherwise would be.  If the subject is set to a `taxon`, it'll be important to configure these instrument data properties to avoid combining all data together into a single model if that is undesirable.

# Profile Item

Once a config file (whether from a menu item or custom created) is added to an Analysis Project, it can be listed with `genome analysis-project show-config`.  A profile item will have a status indicating whether it will be used for analysis.

| Status | Automated processing | Manual processing | Data retention |
|---|---|---|---|
| active | Yes | Yes | Yes |
| inactive | No | Yes | Yes |
| disabled | No | No | No |

* Only `active` configurations will be processed by the GMS automatically, but you can still run builds for `inactive` configurations by running the appropriate `genome model build` commands.
* For `disabled` configurations, builds are prevented from starting and any existing builds are subject to being `abandoned` and having their associated data purged from the system without warning.

# Environment File

The environment file is a special YAML file that provides information on what disk space and compute environment to use to run pipelines.  As an example:

```YAML
disk_group_models: "example_lab_gms"
disk_group_alignments: "example_lab_gms"
disk_group_scratch: "example_lab_scratch"
lsb_sub_additional: "docker(registry.gsc.wustl.edu/apipe-builder/genome_perl_environment:VERSION)"
cwl_runner: "cromwell"
workflow_builder_backend: simple
lsf_user_group: "compute-example_lab"
```
For more information on what values to use for these in the compute1 environment, see the [[Setting up the Analysis Project section of the GMS on compute1|GMS on compute1#setting-up-the-analysis-project]] page.

# Status

The status of an Analysis Project is intended to be used to indicate its lifecycle.

| Status | Automated processing | Data retention | Description |
|---|---|---|---|
| Pending | Off | n/a | This is the initial status when an AnP is created.  This provides an opportunity to ensure all desired configuration is in place before processing begins. |
| In Progress| On | Yes | `genome analysis-project release` switches an AnP to this status and instrument data is processed according to the configuration in the active profile items. |
| Hold | Off | Yes | `genome analysis-project hold` switches an AnP to this status and processing of instrument data is paused until the AnP is released again. |
| Completed | Off | Yes | `genome analysis-project complete` switches an AnP to this status to indicate it is not intended to be used again for processing. | 
| Deprecated | Off | No | `genome analysis-project deprecate` switches an AnP to this status, which will set all configs to `disabled` and subject any data for this AnP to removal. |
| Template | n/a | n/a | This is a special AnP for holding a set of profile items together for copying as a batch to other AnPs via `genome analysis-project copy-config` |
