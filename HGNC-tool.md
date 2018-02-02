Because of the many possible gene symbols and synonyms used across different databases and reference interval lists it is difficult to provide accurate gene based annotations. In order to combat this issue, illumina-pipeline workflow contains several steps and tools that try to convert existing gene symbols into their HGNC declared symbols. 

The program loads the HGNC symbol-synonym database on running.
> LOADED....

Whenever a new gene is created or referred in the program, a dictionary lookup is used to check for possible mismatch regarding its gene symbol and a HGNC symbol is declared for that [Gene object](https://github.com/VillemP/illumina-pipeline/blob/master/TrusightOne/gene.py#L192). Some optimization steps have been implemented but improvements could be made.

In general the lookup will answer the following questions in sequence:
1. Is it a HGNC declared symbol?
2. Is it a HGNC synonym and if so, which HGNC symbol does it correspond to?
3. If both answers are negative the symbol does not exist on the HGNC database.

This internal conversion of gene symbols means that variant annotations will not be missed within the annotation pipeline. Also note that unknown gene symbols are preserved so no loss of data should occur because of this process.

**Note that if the [update tool](https://github.com/VillemP/illumina-pipeline/wiki/Tools#1-omim-hpo-hgnc-update) is used, HGNC declared gene symbols will be updated.** This means that if the update tool is used regularly, the final output tables will contain the latest gene symbols.