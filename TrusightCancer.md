## 1. Pipeline annotation description
Several steps are involved in converting BWA-MEM aligned .BAM files and called variants (SNVs) in .VCF files into annotated Excel tables, which can easily be filtered, highlighted and manipulated to narrow the possible number of variants down to a few candidates.

The steps are as follows:
1. Selecting variants to targeted area with set interval padding
Illumina MiniSeq Trusight Cancer panel output after alignment is not targeted and thus all variants are in the variant files (VCF), even deep intronic variants of unknown significance. In order to reduce the variants to a manageable set GATK SelectVariants tool is used with [user-defined](https://github.com/VillemP/illumina-pipeline/wiki/TrusightCancer#padding) [interval padding](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_engine_CommandLineGATK.php#--interval_padding) to select exonic variants and interval padded (# bps) variants up- and downstream of the exons 

## 2. Configuration file
#### **padding**: 

