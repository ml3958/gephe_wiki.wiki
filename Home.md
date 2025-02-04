# Genotype-phenotype Association Pipeline Wiki

- [1. Methods](#methods)
- [2. Tutorial](#tutorial)
  - [2.1 Environment/Prerequisite Packages](#environmentprerequisite-packages)
  - [2.2 Prepare Input](#prepare-input)
  - [2.3 Run the Pipeline](#run-the-pipeline)
  - [2.4 Parameter Selection](#parameter-selection)
- [3. Utility Programs](#utility-programs)
- [4. Quickstart](#quickstart)


## 1. Methods
<p align="left"><img src="https://github.com/user-attachments/assets/b5b16e3d-4cb6-4c51-bec0-618a72773e1f" height="256" /></p>

Please refer to the [Publication](https://cell.com/XXX) for detailed methods.

## 2. Tutorial
This tutorial will guide you through setting up the environment, preparing input data, running the pipeline, and selecting parameters.

### 2.1 Environment/Prerequisite Packages

Before running the pipeline, ensure you have the following dependencies installed:

### 2.2 Prepare Input
You will need two types of input: **genotype data** (proteins encoded by the genomes of interest) and **phenotype data** (a tab-delimited metadata matrix)



#### 2) Genotype
Firstly, aquire the fasta files that contains the proteins of genomes of interest. The proteins within those .faa files needed to be named as sequence should be renamed as $${\color{blue}genomeID}$$ | $${\color{green}proteinID}$$

Then both the .faa files and the sequences within these files will needed to be renamed 
The pipeline requires these protein sequences in those faa to be renamed following genomeID proteinID
Each 

This can be automatically formatted by the `gephe_preprocess` utility program included in this method.


### 2.3 Run the Pipeline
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

### 2.4 Parameter Selection
Choosing the right parameters is crucial for optimal results. We provide a set of recommended parameters in the [Wiki](./wiki) and the supplementary material of the [Paper].


## 3. Utility Programs
The pipeline includes additional utility scripts to help with:
- Data preprocessing
- Statistical analysis
- Visualization of results

## 4. Quickstart
For a quick test, you can use the provided **motility dataset**:

To be developed....
<!-- 
```bash
git clone https://github.com/your-repo/motility-dataset.git
cd motility-dataset
python run_pipeline.py --input test_data.csv --output results/
```
-->

