## 1. OMIM, HPO, HGNC update
This tool will download [OMIM](https://omim.org/), [HPO](http://human-phenotype-ontology.github.io/), [HGNC](https://www.genenames.org/) terms to improve annotations and to **convert all gene symbols into HGNC declared symbols** where possible.

Running the --update tool requires access to API keys for OMIM. HGNC and HPO external download links are public but can be updated manually in the [annotations.yaml config](https://github.com/VillemP/illumina-pipeline/wiki/Annotations-database-config) (created when running the tool for the first time or created manually beforehand).

### 1.1 First run
* Create an annotations.yaml config file in your illumina-pipeline/pipeline_utility directory.
* 
### 1.2 Regular update
`python illumina_pipe.py --update`
> You are about to download the latest OMIM, HPO and HGNC terms? Do you wish to continue?
`yes`
 The download will no commence based on the settings declared in you annotations.yaml config.
## 2. Gene search
This tool can be used to find genes, custom panels (panel aggregates) or [UK Genomics PanelApp panels](https://panelapp.genomicsengland.co.uk/) panels. The tool will try to find out if your _input query_ is a gene or panel available in your pipeline (specified by your downloaded Panels, Custom panels and genes listed in config.tsoGenes).

The tool will also try to convert gene symbols into their HGNC counterparts as such it is useful to find gene synonyms.

`python illumina_pipe --search`
> Input (case-sensitive) [Ctrl+C to exit]:

## 3. JSON tool
This tool can be used to download, update and maintain gene panels that are used for making specific orders on samples, i.e. the final annotation tables will be autofiltered to show variants of a specific gene panel (e.g. Intellectual Disability or Charcot-Marie-Tooth disease). Gene panels are based on the [UK Genomics PanelApp panels](https://panelapp.genomicsengland.co.uk/). This helps in quickly identifying pathogenic variants based on clinical hypothesis. 

The local representation of the PanelApp data is used to create a stable environment in which to run the pipeline. However updates can be easily downloaded with the same tool.

Currently the tool will not remove old panels from local files, meaning if any panels are removed externally, they will still exist in their previous format locally. **However if a panel is modified, all external modifications will be implemented locally!** This means if a gene is removed from a panel, it will also be removed from your local panel.
### 3.1. Initial downloading of gene panels
1. `python illumina_pipe.py --json`
2. `yes`

### 3.2 Updating gene panels, creating creating summaries and gene tables
1. `python illumina_pipe.py --json`
2. `yes`
3. `no`
4. `ctrl+c`
5. Copy the output files and edit

> Initializing panels...
> Loaded --- gene panels in --- s.

> WARNING: You are about to download the newest gene panels. Do you wish to continue ['yes', 'y'] or load from local data and write human-readable gene tables ['no', 'n'] [Ctrl-c to quit]: 

**'Yes'** will update all gene panels with the latest available data. A summary of all available panels will be written to the query.txt file in tab-delimited table format.

**'No'** will write the output into the files and directories specified in the [config.json_dir field](https://github.com/VillemP/illumina-pipeline/wiki/TrusightOne#json_dir-datangs_datapanels). A text and excel file of panels and genes will be created with the name specified in [config.gene_table](https://github.com/VillemP/illumina-pipeline/wiki/TrusightOne#gene_table-datangs_datapanels_jsoncombined_tables_genestxt). 

**These files will be overwritten when the tool is run!**
_(Copy the file to a new location, use find & replace to remove '.' and then add formatting!)_

A summary of custom combined panels will be written to combined_panels_summary.txt.
### 3.3 Creating custom gene panels (editing code)
Custom gene panels (panels that correspond to a specific orderkey, compile multiple PanelApp panels into one, add or remove single genes, etc) are defined in the [CombinedPanels class](https://github.com/VillemP/illumina-pipeline/blob/8cd2fb53771d774056e601a7dcc68e07277f1f6a/TrusightOne/gene_panel.py#L111). Adding or changing these panels is simple:

`self[('key', 'otherkey')] = [panel for panel in handler.panels if panel.id == "some_PanelApp_key" or "ABC1" in panel.genes]`

## 4. Legacy tools