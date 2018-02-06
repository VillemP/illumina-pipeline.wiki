## 1. Pipeline annotation description
Several steps are involved in converting BWA-MEM aligned .BAM files and called variants (SNVs) in .VCF files into annotated Excel tables, which can easily be filtered, highlighted and manipulated to narrow the possible number of variants down to a few candidates.

The steps are as follows:
### 1.1 Combine variants
This step will use GATK [CombineVariants](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_variantutils_CombineVariants.php) to create a database of all samples that have run through the pipeline for annotation statistics. The final output excel table will contain a column that will represent the number of times any specific variant has occured.
### 1.2 Selecting variants to targeted area with set interval padding
Illumina MiniSeq Trusight Cancer panel output after alignment is not targeted and thus all variants are in the variant files (VCF), even deep intronic variants of unknown significance. In order to reduce the variants to a manageable set GATK SelectVariants tool is used with [user-defined](https://github.com/VillemP/illumina-pipeline/wiki/TrusightCancer#padding-10) [interval padding](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_engine_CommandLineGATK.php#--interval_padding) to select exonic variants and interval padded (# bps) variants up- and downstream of the exons.

`java -Xmx10g -jar {0}
                           -T SelectVariants
                           -R {1}
                           -V {2}
                           -L {3}
                           -o {4}
                           -ip {5}.format(config.toolkit, config.reference,
                                            sample.vcfpath, config.targetfile,
outfile, config.padding`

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
Data is added to variants based on the gene the variant affects. For example, if a variant occurs in the gene CFTR, additional information regarding the gene is added to the variant INFO field from which columns are extracted in the final excel table.

Data is added from:
* OMIM 
* HPO terms
* Panels.txt _(This document contains additional panels the gene belongs to, for example pathogenic variants in the TP53 gene are to be reported according to the ACMG Incidental findings guideline)_.

The data is added using [vcfmanipulator.py](https://github.com/VillemP/illumina-pipeline/blob/master/pipeline_utility/vcf_manipulator.py) which takes in a text file containing GENE symbols and corresponding tab seperated DATA. If the variant corresponds to GENE, DATA is added to the variant. The text files can contain as many DATA fields for a GENE symbol as required.
## 2. Configuration file
**!MiniseqConfig**
_(Mandatory header line)_
##### db_directory: /data/NGS_data/var_db_miniseq/
_(Path to where the combined database VCF file will be stored)_
##### db_name: miniseq-named-targeted-merged-n
_(Name of combined VCF file serving as the local database of variants)_
##### db_vcf_list_name: vcfs-sample-path.list
_(A list of all samples (vcfs) and where they're located. Used with the -L trigger in GATK CombineVariants. Located in **db_directory**)_
##### vcf_storage_location: /data/TSC_temp/miniseq_pipe/vcfs/
_(Path to the folder containing all the VCF files. VCFs will be stored here on each run, their paths recorded in **db_vcf_list_name**.)_
##### logfile: Miniseq-log.txt
_(Name of your log file)_
##### toolkit: /NGS_programs/GenomeAnalysisTK-3.6/GenomeAnalysisTK.jar
_(Path to your GATK file)_
##### reference: /data/NGS_data/hg19/ucsc.hg19.fasta
_(Path to your hg19 (fasta) reference file
##### targetfile: /data/TSC_temp/miniseq_pipe/coverage/trusight_cancer_manifest_aUsed.bed
_(Path to your .bed target file. Usually contained in the TSC run folder, that was used for alignment)_
##### refseq: /data/TSC_temp/miniseq_pipe/coverage/trusight_cancer_genes_sorted.refSeq
_(Path to the sorted refSeq file)_ 
##### padding: 10
_(Number of basepairs to be padded up- and downstream of targeted regions when selecting variants (this is used to remove deep intronic variants))_ 
##### annotator: /NGS_programs/annovar/table_annovar.pl
_(Path to your ANNOVAR)_
##### annotation_db: /NGS_programs/annovar/humandb/
_(Path to ANNOVAR's DB location)_
##### custom_annotation_dir: /data/NGS_data/Annotations/
_(Path containing the custom annotation text files, OMIM, HPO, HGNC data after using the [update tool](https://github.com/VillemP/illumina-pipeline/wiki/Tools#1-omim-hpo-hgnc-update)_
##### snpsift: /NGS_programs/snpEff/SnpSift.jar
_(Path to the SnpSift .jar package)_
## 3. Running the pipeline
The tool can be run in either batch mode or sample mode.

The simplest way to run the pipeline for TrusightCancer is **batch mode**. This will find all VCFs and concurrent BAMs in a project directory and uses these as unique samples:

`cd to project_dir`

`python ~/illumina-pipeline/MiniseqPipeline.py --batch`

**Sample mode** can be used to rerun specific VCF files or select a few samples in a project directory:

`python ~/illumina-pipeline/MiniseqPipeline.py --sample SAMPLE_ID1 SAMPLE_ID2...`
### 3.1. Pipeline arguments
Additional arguments are:
#### 1. --no_replace  or -r
_(If the sample name in the current pipeline run is not unique, e.g. it is a rerun, the program will replace the older VCF with the newer copy, regardless of the content of the variants. This setting allows to keep both non-unique sample VCFs in the local database. The sample will instead be renamed and added.)_
#### 2. --keep or -k
_(Enabling this argument will keep intermediary files.)_
#### 3. --old or -o
_(This will create configuration files for a script-based older version of the pipeline. Deprecated.)_
#### 4. --test or -t
_(Used in a developer setting.)_
## 4. Output
### 4.1 Output files
For each sample the working directory will contain an excel table SAMPLE_NAME.PADDING.xlsx, SAMPLE_NAME.PADDING.vcf targeted variant file and a folder SAMPLE_NAME_coverage for coverage files. 

### 4.2 Output table
The output excel file will contain 3 sheets. The main sheet will contain the annotated variants with Excel's autofilter active. The active autofilters are contained in the [Miniseq Filterset](https://github.com/VillemP/illumina-pipeline/blob/master/miniseq/miniseq_excel_filters.py) class and by default filter in following variants:
1. QUAL > 30
2. ExaC frequency of the allele is <0.05
3. Variant type is nonsynonymous SNV, stopgain, stoploss, frameshift, unknown or blank

The Miniseq Filterset also contains post-processing rules for the sheets which by default create rs-hyperlinks, make ANNOVAR annotations as human-readable as possible (converting underscores to spaces) for the main sheet.

The second sheet contains general coverage data (which is also available in run reports). 
The third sheet contains target specific (per gene) coverage (e.g. if all exons of TP53 are in the .BED target file, what is the average coverage of the aligned fragments matching the targets - 97%@ >50x, 99% @ 20x, 100% @ 5x etc). 


