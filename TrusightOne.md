## Pipeline description
## Configuration file

The configuration file should be located in the same folder as your python script illumina_pipe.py All fields can be edited to your corresponding work environment. 

**!TruesightOneConfig** _(required line for the config reader/generator)_

##### **json_dir**: /data/NGS_data/panels/ 
_(This is where PanelApp .json files will be stored)_

##### **db_directory**: /data/NGS_data/tso 
_(Directory for the location of combined VCF files)_

##### **db_name**: TSO_combined.n 
_(Name of combined VCF files --> converted to name+currentDB)_

##### **db_base_n**: 1000 
_(The number of samples in a "base" combined VCF file, for example if the first "sample" VCF in db_vcf_list_name is a combined VCF of 1000 samples, this field would set to 1000, otherwise 0)_

##### **db_vcf_list_name**: vcfs-sample-path.list 
_(file that contains all the VCFs to be combined)_

##### **vcf_storage_location**: /data/NGS_data/tso/vcfs 
_(Full path to a folder where all VCFs are stored, including the db_vcf_list_name file)_

##### **logfile**: TSO-pipe-log.txt 
_(logs the entire output into this file inside the working directory)_

##### **toolkit**: /NGS_programs/GenomeAnalysisTK-3.6/GenomeAnalysisTK.jar
_(path to your GATK)_

##### **reference**: /data/NGS_data/hg19/ucsc.hg19.fasta
_(path to your reference file)_

##### **targetfile**: /data/NGS_data/TruSight_One_v1.1.hg19.bed
_(path to your target file [usually included with the run])_

##### **refseq**: /data/NGS_data/TSO_refSeq_correctedGeneNames.NMonly.hg19.sorted.txt 
_(refSeq file sorted to work with GATK)_

##### **annotator**: /NGS_programs/annovar_latest/table_annovar.pl 
_(path to your ANNOVAR)_

##### **annotation_db**: /NGS_programs/annovar/humandb/ 
_(path to ANNOVAR's database)_

##### **custom_annotation_dir**: /data/NGS_data/Annotations/ 
_(contains the output from the Update tool)_

##### **snpsift**: /NGS_programs/snpEff_4.3/snpEff/SnpSift.jar
 _(path to your SnpSift)_

##### **tsoGenes**: /data/NGS_data/panels_json/TSO_exp_coverage.txt 
_(path to your [NGS panel gene list](https://github.com/VillemP/illumina-pipeline/wiki/Setup#3-ngs-panel-gene-lists))_

##### **hgncPath**: /data/NGS_data/Annotations/hgnc_symbols.txt 
_(path to the [downloaded HGNC symbols](https://github.com/VillemP/illumina-pipeline/wiki/Setup#35-download-final-additional-data) table)_

##### **gene_table**: /data/NGS_data/panels_json/combined_tables_genes.txt
 _(Output path for JSON tool. This file will also be turned into an excel document. Overwritten if the JSON tool is run.)_

***

## Dependancies