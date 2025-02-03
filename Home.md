# Genotype-phenotype Association Pipeline Wiki

## Methods
<p align="left"><img src="https://github.com/user-attachments/assets/b5b16e3d-4cb6-4c51-bec0-618a72773e1f" height="256" /></p>

Please refer to the [Publication](https://cell.com/XXX) for detailed methods.


## Catalog
- [Tutorial](#tutorial)
  - [Environment/Prerequisite Packages](#environmentprerequisite-packages)
  - [Prepare Input](#prepare-input)
  - [Run the Pipeline](#run-the-pipeline)
  - [Parameter Selection](#parameter-selection)
- [Quickstart](#quickstart)
- [Utility Programs](#utility-programs)


## Tutorial
This tutorial will guide you through setting up the environment, preparing input data, running the pipeline, and selecting parameters.

### Environment/Prerequisite Packages

Before running the pipeline, ensure you have the following dependencies installed:

### Prepare Input
You will need two inputs:

#### 1) Proteome fasta files
Each sequence should be renamed as $${\color{blue}genomeID}$$ | $${\color{green}proteinID}$$
This can be automatically formatted by the `gephe_preprocess` utility program included in this method.

#### 2) Metadata (tab-delimited)
- **First column:** `taxon_oid`, a unique identifier for each taxon that matches the $${\color{blue}genomeID}$$ in the corresponding `.faa` file.  
- **Second column:** `filepath`, the path to the corresponding `.faa` file for each taxon.  
- **Phenotype column:** A user-defined column name, which can be placed in any position after the `taxon_oid` and `filepath` columns. This column should contain any phenotypic information associated with each taxon, such as growth rate or antibiotic resistance. The name of this column will be used as a variable for pipeline input.
- **Additional columns:** Any other columns are optional.

Example: 
The metadata for samples exhibiting the phenotype for which the genetic determinants are being identified.
For example, if you’re looking for mouse-specific colonization factors, you could select the rows with values being `0` in the `is_mouse` column.
![Screenshot 2025-02-03 at 18 06 49](https://github.com/user-attachments/assets/dd869a94-8177-4f51-a227-b905fbb8b81d)




### Run the Pipeline
To execute the pipeline, use the following command:
```bash

Cross-species microbial genotype phenotype association for functional module discovery

Author: Menghan Liu
Tavazoie lab @ Columibia University

SYNTAX:
  gephe COMMAND [Options] <metadata> <metadata_pos> <phenotype_colname> <alignment_dir> <result_dir>

COMMAND:
  all         Run complete pipeline [align -> associate -> pog -> module]
  align       Align proteins
  associate   Associate proteins with the phenotype
  pog         Select phenotype-conferring proteins and convert to POGs
  module      Assign POGs to modules
  help        Show this message

OPTIONS:
  general:
    -h, --help 		show help message

  COMMAND all:
    --skip-align
    --skip-align-associate

  COMMAND align:
    -a, --aligner_to_use  alignment tool to use ("diamond" or "mmseqs")         <default: diamond>
    -q, --align_query_c   alignment query coverage cutoff                       <default: 66>
    -s, --align_subject_c alignment query coverage cutoff                       <default: 50>
    -e, --align_e         alignment evalue cutoff                               <default: 1e-10>
    -k, --align_k         alignment max hits                                    <default: 10000>
    -n, --align_n         # of parallel jobs                                    <default: 50>


  COMMAND pog:
    -t, --top_perc  top percentage (%) as phenotype-conferring proteins <default: 0.2>
    -i, --mcl_i     MCL I value                                         <default: 1.4>
    -p, --pp_mode   phylogenetic profile "binary|proportion|evalue"     <default: binary>
    -b, --pp_bc     cutoff for binary phylogenetic profiles             <default: 0.5>
    -f, --pog_frac  fraction of proteins as representatice sequence     <default: 1>

  COMMAND module:
    -m, --module_n 	# of modules  <default: 20>
```
Additional configuration options can be found in the documentation.

### Parameter Selection
Choosing the right parameters is crucial for optimal results. We provide a set of recommended parameters in the [Wiki](./wiki) and the supplementary material of the [Paper].

## Quickstart
For a quick test, you can use the provided **motility dataset**:

To be developed....
<!-- 
```bash
git clone https://github.com/your-repo/motility-dataset.git
cd motility-dataset
python run_pipeline.py --input test_data.csv --output results/
```
-->

## Utility Programs
The pipeline includes additional utility scripts to help with:
- Data preprocessing
- Statistical analysis
- Visualization of results

For more details, see the [Utility Programs](./wiki/utility-programs) section.
