## 1. Pipeline description
Several steps are involved in converting BWA-MEM aligned .BAM files and called variants (SNVs) in .VCF files into annotated Excel tables, which can easily be filtered, highlighted and manipulated to narrow the possible number of variants down to a few candidates.

### 1.1 Combine variants
This step creates a combined VCF file from all previous runs to provide a local environment (lab-) specific frequency database for variants. GATK [CombineVariants](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_variantutils_CombineVariants.php) is used to create a database of all samples that have run through the pipeline for annotation statistics. The final output excel table will contain a column that will represent the number of times any specific variant has occured.
### 1.2 Heterogeneity
Calculating the sex of each sample from the X chromosome and output it as a table. This can be used as a sanity check and quality control: do sample sexes match up? GATK CombineVariants with basic settings and VCFTools is used to generate this data.

`"vcftools --vcf INPUT "
                               "--remove-filtered-all --chr chrX "
                               "--from-bp 2699520 --to-bp 154931043 "
"--het --out OUTPUT`
### 1.3 Annotation
Annotation is performed using ANNOVAR with the following settings.

`perl ANNOVAR.pl INPUT annovar_db_location -buildver hg19 
                           -out OUTPUT 
                           -remove -protocol 
                           refGene,avsnp147,1000g2015aug_all,1000g2015aug_eur,exac03,ljb26_all,clinvar_20170130 
                           -argument -hgvs,-hgvs,-hgvs,-hgvs,-hgvs,-hgvs,-hgvs
                           -operation g,f,f,f,f,f,f
                           -nastring .
                           -otherinfo
-vcfinput`

### 1.4 Add gene based custom annotations
An internal [HGNC tool](https://github.com/VillemP/illumina-pipeline/wiki/HGNC-tool) is used to convert all gene symbols to HGNC specified terms. This includes the gene symbols in the variants and symbols in annotations (for example gene symbols within the Standard Mutation Nomenclature columns are converted to HGNC specified strings). If a gene symbol within the variant or annotation is already a HGNC term or it does not correspond to any known HGNC symbol, no changes are made. Gene synonyms are converted to their HGNC declared standard symbols.

Data is added to variants based on the gene the variant affects. For example, if a variant occurs in the gene CFTR, additional information regarding the gene is added to the variant INFO field from which columns are extracted in the final excel table.

Data is added from:
* OMIM 
* HPO terms
* Panels.txt _(This document contains additional panels the gene belongs to, for example pathogenic variants in the TP53 gene are to be reported according to the ACMG Incidental findings guideline)_.

The data is added using [vcfmanipulator.py](https://github.com/VillemP/illumina-pipeline/blob/master/pipeline_utility/vcf_manipulator.py) which takes in a text file containing GENE symbols and corresponding tab separated DATA. If the variant corresponds to GENE, DATA is added to the variant. The text files can contain as many DATA fields for a GENE symbol as required.
## 2. Configuration file

The configuration file should be located in the same folder as your python script illumina_pipe.py All fields can be edited to your corresponding work environment. 

**!TruesightOneConfig** _(required line for the config reader/generator)_

##### **json_dir**: /data/NGS_data/panels/ 
_(This is where PanelApp .json files will be stored)_

##### **db_directory**: /data/NGS_data/tso 
_(Directory for the location of combined VCF files)_

##### **db_name**: TSO_combined.n 
_(Name of combined VCF files --> converted to name+currentDB)_

##### **db_base_n**: 1000 
_(The number of samples in a "base" combined VCF file, for example if the first "sample" VCF in db_vcf_list_name is a combined VCF of 1000 samples, this field would have to be set to 1000, otherwise 0)_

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

## 3. Dependencies
Python libraries:
1. scandir (improves loading time)
2. 

## 4. Commands
usage: TruesightOne pipeline command-line tool [-h]
                                               [-b | -s SAMPLES [SAMPLES ...]
                                               | -o | -j | -u | --search
                                               [SEARCH]] [-p PANELS]
                                               [--overwrite] [-a] [-c] [-t]
                                               [-k] [-l] [-g] [-m NCPUS]

optional arguments:
  -h, --help            show this help message and exit
  -b, --batch           Find all unique .vcf files and their matching .bams.
                        in the current directory tree. Program will only run
                        if each vcf has a matching .bam file.
  -s SAMPLES [SAMPLES ...], --samples SAMPLES [SAMPLES ...]
                        Followed by a list of unique sample identifiers e.g.
                        -s E0000001 E000002 E0000003 which are to be run
                        through the pipeline. Will only run if samples have a
                        matching vcf and bam file.
  -o, --old             Creates text based config files for shell scripts.
                        Automatically updates the variant database.
  -j, --json            Updates the existing JSON panel database. Can also
                        write the tab delimited table of all panels (version
                        1.0 and upper) and/or table of combined panels.
  -u, --update          Updates the custom annotations for HPO, OMIM terms.
  --search [SEARCH]     The gene tool is a tool to help search for genes and
                        panels covered by Truesight One from custom panels,
                        PanelApp panels and HGNC gene symbols.
  -p PANELS, --panels PANELS
                        The input file that determines the genes or panels
                        that will be marked in the final excel file (column
                        GeneReq) with an extra annotation (ORDERED for genes
                        and PANEL_KEY/PANEL_ID/PANEL_NAME) for each gene
                        represented in the panel). Genes can have numerous
                        annotations depending on the complexity of the order.
                        An example --panels panels.txt file has one or more
                        samples (matching the --samples or --batch arg with
                        the structure SAMPLE_ID_1<tab>PANEL_NAME_1, PANEL_2,
                        PANEL_ID, etc<tab>GENE1, DMD, FBN1 or -<newline>
                        SAMPLE_ID_2<tab>PANEL_2<tab>-\n
                        SAMPLE_ID_3<tab>-<tab>GENE2, DMD, FBN1\n
  --overwrite           Will skip copying the VCF file to the VCF directory
                        specified in the config file(overwrites VCF in the
                        DB).Useful in a test scenario when running large
                        batches repeatedly
  -a, --annotate        The output will contain a table with the annotated
                        variants. Run this explicitly for annotations
  -c, --coverage        Calculates the coverage tables for the sample's order
                        and adds it to the output excel file new pages.
  -t, --testmode        Skips the variant DB recompilation (CombineVariants)
                        step, expects the DB to exist.
  -k, --keep            Keep intermediary annotation and coverage files.
  -l, --legacy          Create the list files required for running legacy bash
                        scripts.
  -g, --gendercheck     Calculate the heterogenity for each sample and output
                        it as a table.
  -m NCPUS, --ncpus NCPUS
                        The number of CPUs dedicated to the annotation
                        process.