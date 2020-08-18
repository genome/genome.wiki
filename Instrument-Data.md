# Instrument Data

Sequence instrument data represents raw DNA or RNA sequence from a particular sample.

## Automation

[TODO: ENTER DOCS ON BQM, CQID and other internal automation performed at MGI]

## Commands

### Assign

Instrument Data is typically assigned to a [[Model|Model]] using one of the `genome model instrument-data assign` sub-commands.

```
genome model instrument-data assign --help
```


#### Analysis Project 

For assigning all compatible data from a single analysis-project. This will be what the cron uses going forward to assign data for automated processing.

```
genome model instrument-data assign analysis-project --help
```

#### Expression

For assigning specific instrument data by ID or with a "boolean expression" (like library.name="example").

```
genome model instrument-data assign expression --help
```

#### Compatible

For trying to automatically determine what instrument data to assign to the model. This will generally match the model's subject and the sample's extraction type, among other criteria.

```
genome model instrument-data assign all-compatible --help
```

#### Flow Cell

For assigning all data for a single flowcell.

```
genome model instrument-data assign flowcell --help
```


# Imported Instrument Data

## Introduction

Imported instrument data are a specific class of instrument data. The GMS supports the import of sequence data.  This tutorial will focus on the import process of Illumina aka. Solexa instrument data in the form of FASTQ files or BAM files (unaligned or aligned). There are some required entities that must exist in order to create new imported instrument data. The one required entity is a library which has a dependency tree that must be satisfied in order to exist going all the way back to the Organism or Species for which the data belongs to.

## Required Inputs

### Species

It's likely a species already exists for your data in the GMS database.  Below is an example search for 'human'.  If you can not find the species, please make an issue in the JIRA queue 'BGAS' for help finding the appropriate species and/or making a new one.

```
genome taxon list name~human
ID           NAME                                SPECIES_LATIN_NAME                                      NCBI_TAXON_ID   LOCUS_TAG    DOMAIN
--           ----                                ------------------                                      -------------   ---------    ------
1653198737   human                               Homo sapiens                                            9606            <NULL>       Eukaryota
2854179919   human herpesvirus 6                 Roseolovirus human herpesvirus 6                        <NULL>          GCWU001948   Unknown
2867710852   Mastadenovirus human adenovirus C   Mastadenovirus human adenovirus C human adenovirus 5    28285           GCWU003054   Unknown
```

### Individual

The individual is the specific person, animal or instance of a species from which the sample was collected.  Occasionally this is also referred to as the "source" of a sample. Generally data submission centers have a parallel entity that has been given a de-identified identifier in the form of a number or barcode. If there is a possibility this individual was previously sequenced at MGI or that this data was part of a previous study, such as TCGA, where an individual may already exist, then it's best to look for the existence of the individual using the identifier provided by the collaborator or data submission center.

```
genome individual list name~69-8453
ID           NAME           UPN            SPECIES_NAME   COMMON_NAME   GENDER
--           ----           ---            ------------   -----------   ------
2890259770   TCGA-69-8453   TCGA-69-8453   human          <NULL>        unspecified
```

If no individual exists, then you will need to create one.  Naming is most certainly the hardest part.  A suggestion is to use a unique prefix, ex. GDC, to represent the source of the data,ex. Genomic Data Commons, followed by the unique identifier provided with the data, ex. 0001.  In this example we will make an individual with a name of 'GDC-0001'. For short, we will also make a common_name of 'GDC1'. We will use the taxon_id for 'human' of 1653198737.

```
genome individual create --taxon=1653198737 --name=GDC-0001 --upn=0001 --description='An example individual 0001 from GDC.' --common-name=GDC1
```

In order to list the individual after it's been created:

```
genome individual list --filter name=GDC-0001
```

### Sample

Now that we have identified an existing Individual or created one anew, we should have a GMS ID for that individual that can be used to find existing samples or create new samples.  For the existing TCGA individual we will find existing samples:

```
genome sample list --filter individual.id=2890259770
ID                                 NAME                           SPECIES_NAME   INDIVIDUAL_COMMON_NAME   COMMON_NAME   TISSUE_LABEL   TISSUE_DESC   EXTRACTION_TYPE   EXTRACTION_LABEL               EXTRACTION_DESC
--                                 ----                           ------------   ----------------------   -----------   ------------   -----------   ---------------   ----------------               ---------------
2890259766                         TCGA-69-8453-01A-12D-2323-08   human          <NULL>                   tumor         <NULL>         <NULL>        genomic dna       TCGA-69-8453-01A-12D-2323-08   <NULL>
b06e9de5dd22423cba74defc024ead08   TCGA-69-8453-01A-12R-2326-07   human          <NULL>                   tumor         <NULL>         <NULL>        rna               TCGA-69-8453-01A-12R-2326-07   <NULL>
```

If a new sample is required for your data, here is an example command for create an RNA sample.  Please see the '–help' option for all parameters, but 'genomic dna' is typically the other value used.  Other typical common names are 'normal', 'xenograft', etc.

```
genome sample create --source=GDC-0001 --extraction-type='rna'  --extraction-label=ABCD --name=GDC-0001-ABCD --common-name=tumor
```

In order to list this sample after creation:

```
genome sample list --filter name=GDC-0001-ABCD
```

### Library

Now we need to identify or create a library for our imported data.  Typical naming conventions for imported instrument data libraries use an extension of `extlbs` as seen in our TCGA example:

```
genome library list --filter sample.id=b06e9de5dd22423cba74defc024ead08
ID                                 NAME                                   SAMPLE_ID
--                                 ----                                   ---------
22d4290f61064f87adfa5ea51b963749   TCGA-69-8453-01A-12R-2326-07-extlibs   b06e9de5dd22423cba74defc024ead08
```

When creating a new library you can stick to the 'extlibs' convention or use another convention of 'lib1', 'lib2' and so on for multiple libraries that may use different protocols:

```
genome library create --name=GDC-0001-extlibs --sample=GDC-0001-ABCD --protocol='TruSeq mRNA Stranded' --transcript-strand='firststrand'
```

### Meta-Data

Additional meta data about the instrument data is often useful to provide when available.  For instance, the flow cell identifier or run name for Illumina sequence data. For Exome or targeted sequence data, the target_region_set_name is likely required to generate the correct coverage metrcis.  These properties are not required and will require mapping the meta-data to the appropriate Instrument Data properties. If you have questions about which values should be used for instrument data properties, feel free to open a JIRA issue in the 'BGAS' queue.

## Import

### Trusted Data

The "trusted-data" importer is now the preferred method to import data that the user is confident in how the data is formatted and the expectations for the formatting by downstream CWL Pipelines. This would include the names of the files, directory structure, as well as the format: FASTQ, BAM, etc. The "basic" importer performs numerous file manipulations, reformatting, and attempts to sanitize the data from all alignment info, etc. Please use the "trusted-data" importer as of March 2020.

In principle the trusted-data importer can accept any sort of files.  To run standard GMS pipeline menu items, there are some conventions: FASTQs should be individually GZIPped and their filenames should `sort` in read order.  For BAM files, other importers would name them "all_sequences.bam" so some tools may expect this. 

```
genome instrument-data import trusted-data --help

USAGE
 genome instrument-data import trusted-data --analysis-project=? --import-source-name=?
    --library=? --source-directory=? --import-format=? --read-count=? [--description=?]
    [--instrument-data-properties=?[,?]]

REQUIRED INPUTS
  analysis-project
    Analysis project to assign to the created instrument data.
  import-source-name
    Organization or site name/abbreviation from where the source was generated or downloaded.
  library
    Library to use.  It must exist.
  source-directory
    Source directory to import.
  import-format
    The format of the instrument data. Setting certain values (e.g. "bam") will enable additional
    features in the GMS.
    examples:
    bam, fastq, sanger fastq, genotype microarray
  read-count
    The read count for the instrument data

OPTIONAL INPUTS
  description
    Description of the data.
  instrument-data-properties
    Name and value pairs to add to the instrument data. Separate name and value with an equals (=)
    and name/value pairs with a comma (,).

DESCRIPTION
    Import a directory of sequence file(s). The directory will be copied as-is with no validation
    of the data format.

    Instrument Data Properties Name and value pairs to add to the instrument data. Separate name
    and value with an equals (=) and name/value pairs with a comma (,).

      e.g., 'read_length=100,sequencing_platform=solexa,run_name=TEST12345-6-AAAAAA'

      If the data has already been aligned, the reference_sequence_build_id property can be used to link the correct reference.
```

### Basic

This importer should still function, but support for it has been abandoned as of March 2020. The importer may work, but there are no guarantees that will either do what you expect or succeed. It will remain as a legacy command, but see above for the "trusted-data" importer for any new projects were the data is properly formatted and the CWL Pipeline expects the input file format, naming, directory structure, etc.

Below is the help docs for the basic importer.  The required arguments are the Analysis Project (AnP), the import source name, ex. GDC, the library that we created or identified above and lastly the source files in a comma delimited list.  For FASTQ, put read 1 first followed by read 2.  For BAMs simply provide the path to the BAM file.

```
genome instrument-data import basic --help

USAGE
 genome instrument-data import basic --analysis-project=? --import-source-name=?
    --library=? --source-files=?[,?] [--base-working-directory=?] [--downsample-ratio=?]
    [--description=?] [--instrument-data-properties=?[,?]]

REQUIRED INPUTS
  analysis-project
    Analysis project to assign to the created instrument data.
  import-source-name
    Organization or site name/abbreviation from where the source was generated or downloaded.
  library
    Library to use.  It must exist.
  source-files
    Source files to import. If importing fastqs, put the file containing the forward [read 1] reads
    first.

OPTIONAL INPUTS
  base-working-directory
    Base working directory to use when running the import. A temporary directory will be made
    inside this directory, and removed when the import fails or completes.
  downsample-ratio
    Ratio of reads to keep. A value of 0.01 means keep 1 in 100 reads. Specify a value to the
    hundreths place (0.00) that is greater than 0, and less than 1.
  description
    Description of the data.
  instrument-data-properties
    Name and value pairs to add to the instrument data. Separate name and value with an equals (=)
    and name/value pairs with a comma (,).

DESCRIPTION
    Import sequence files into GMS. All files will be converted to SAM format and stored as BAM.

    Source Files Types Notes FASTQ Can be remote, tar'd and/or gzipped. BAM, SAM Will be split by
    read group. SRA Aligned and unaligned reads will be dumped. SRAs are known to produce
    unreliable BAM files.

    Instrument Data Properties Name and value pairs to add to the instrument data. Separate name
    and value with an equals (=) and name/value pairs with a comma (,).

      Example...set flow_cell_id to 'AXXAX' and the index sequence to 'AATTGGCC' on the created instrument
       data entities:

      flow_cell_id=AXXAX,index_sequence=AATTGGCC
```

