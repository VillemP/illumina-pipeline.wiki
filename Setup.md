This guide will enable you to set up the pipeline for both [TrusightCancer](https://github.com/VillemP/illumina-pipeline/wiki/TrusightCancer) and [TrusightOne](https://github.com/VillemP/illumina-pipeline/wiki/TrusightOne) pipelines but can be adapted for other Illumina-based data. It's a good idea to follow the setup guides for each program described in **Additional Steps**, ensure the programs can run tools without errors and then move on to this setup.

## 1. Downloading
In order to download the illumina-pipeline and all of its parts, clone the repository to a desired location:

`cd to a directory`

`git clone https://github.com/VillemP/illumina-pipeline.git`

No building is required.

## 2. Additional steps
### 2.1 External programs
The pipeline runs using several external program executables and thus the following programs are needed:
1. [GATK v3.6](https://software.broadinstitute.org/gatk/)
2. [ANNOVAR](http://annovar.openbioinformatics.org/en/latest/)
3. [SnpSift](http://snpeff.sourceforge.net/SnpSift.html)
4. [VCFTools](https://vcftools.github.io/index.html)
5. [OMIM API access](https://omim.org/api) (an API key is required)

Licenses for some programs are required and access is granted by each entity.
Download and install these programs according to the respective resources in the links given and take note of where the applications are located (e.g. ~/NGS/programs/GATK/gatktoolkit.jar) for the pipeline configuration file.
### 2.2 External data
Downloading and saving external data is required for quick annotations. Approximately 50GB of disk space will be required.
#### 1. ANNOVAR DB
Additional data is required for ANNOVAR annotations according to this [guide](http://annovar.openbioinformatics.org/en/latest/user-guide/startup/).
#### 2. Reference genome
A reference genome for GATK (hg19/GRCh37) from [1000genomes](ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/) or [UCSC](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/bigZips/).
#### 3. NGS panel gene lists
A list of genes that is covered on the sequenced panel (e.g. [Truesight One Expanded gene list](https://support.illumina.com/downloads/trusight_one_sequencing_panel_product_file.html) or [Miniseq gene list](https://www.illumina.com/content/dam/illumina-marketing/documents/products/gene_lists/gene_list_trusight_cancer.xlsx) in text format, with each gene followed by the tab seperated average coverage percentage value [values 0.0 ... 100.0], can be set to 0.0 for now).
> CFTR\t0.0

#### 4. Local OMIM, HPO, HGNC data
After configuration PanelApp gene panel, OMIM, HPO, HGNC data [must be downloaded](https://github.com/VillemP/illumina-pipeline/wiki/Setup#35-download-final-additional-data) using the built in [tools](https://github.com/VillemP/illumina-pipeline/wiki/Tools). This data is used to annotate the variants based on the gene where the variant is located.


## 3. Configuration
### 3.1 Create configuration file 
Create an empty configuration file with either the name and file extension miniseq.yaml or tso.yaml depending on the pipeline.
***
### 3.2 First run
Run the pipeline with the command:

`python ~.../illumina_pipeline/illumina_pipeline.py` or `python ~.../illumina_pipeline/miniseq_pipeline.py`

This will populate the config files with fields.

***
### 3.3 Fill in the fields in the config
Fill out the fields with the locations of your corresponding directories or API keys.
Check the [TrusightCancer configuration file](https://github.com/VillemP/illumina-pipeline/wiki/TrusightCancer#2-configuration-file) and [TrusightOne configuration file](https://github.com/VillemP/illumina-pipeline/wiki/TrusightOne#2-configuration-file) pages for more info.
***
### 3.4 Download PanelApp gene panel data
Download the PanelApp panels using the built in tool (configs must be filled out). **Skip this step if only using TrusightCancer (Miniseq) pipeline.**

`python ~/illumina_pipe/illumina_pipeline.py --json`

Follow the [tool guide](https://github.com/VillemP/illumina-pipeline/wiki/Tools#3-json-tool) for more information on this tool and how to create concise human-readable gene tables for gene panels.
***
### 3.5 Download final additional data

The OMIM, HPO, HGNC data used for annotations can be downloaded using the [update tool](https://github.com/VillemP/illumina-pipeline/wiki/Tools#omim-hpo-hgnc-update). Configs must be filled out. Required for both pipelines.

`python ~/illumina_pipe/illumina_pipeline.py --update`
