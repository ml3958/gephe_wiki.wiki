- [1. Methods](#1-methods)
- [2. Tutorial](#2-tutorial)
  - [2.1 Environment/Prerequisite Packages](#21-environmentprerequisite-packages)
  - [2.2 Prepare Input](#22-prepare-input)
    - [2.2.1 prepare phenotype data](#221-Phenotype-matrix)
    - [2.2.2 prepare genotype data](#222-genotype)
  - [2.3 Run the Pipeline](#23-run-the-pipeline)
  - [2.4 Parameter Selection](#24-parameter-selection)
- [3. Utility Programs](#3-utility-programs)
- [4. Quickstart](#4-quickstart)


# 1. Methods
<p align="left"><img src="https://github.com/user-attachments/assets/b5b16e3d-4cb6-4c51-bec0-618a72773e1f" height="256" /></p>

Please refer to the [paper](https://cell.com/XXX) for detailed methods.

# 2. Tutorial
This tutorial will guide you through setting up the environment, preparing input data, running the pipeline, and selecting parameters. In the original paper on genotype-habitat colonization, we used the terms **colonization factors** and **colonization modules**. However, in this tutorial, we will use **protein orthogroups (POGs)** to refer to these factors in a more generalized manner, as the pipeline can be applied to phenotypes beyond colonization.

## 2.1 Environment/Prerequisite Packages

Before running the pipeline, ensure you have the following [dependencies](https://github.com/ml3958/gephe/blob/main/environment.yml) installed.

## 2.2 Prepare Input
You will need two types of input: **genotype data** (proteins encoded by the genomes of interest) and **phenotype data** (a tab-delimited metadata matrix)

### 2.2.1 Phenotype matrix
Tab-delimited matrix that contains the below columns:
- **First column:** `taxon_oid`, a unique identifier for each taxon that matches the $${\color{blue}genomeID}$$ in the corresponding `.faa` file.  
- **Second column:** `filepath`, the path to the corresponding `.faa` file for each taxon.  
- **Phenotype column:** A user-defined column name, which can be placed in any position after the `taxon_oid` and `filepath` columns. This column should contain any phenotypic information associated with each taxon, such as growth rate or antibiotic resistance. The name of this column will be used as a variable for pipeline input.
- **Additional columns:** Any other columns are optional.

The following is an example of a metadata matrix, where the is_mouse column contains binary values: 0 for human gut microbes and 1 for mouse gut microbes. This classification allows for the enrichment of mouse-specific colonization factors relative to those in humans.

| taxon_oid      | filepath                                                                                                  | ecosystem | is_mouse |
|---------------|----------------------------------------------------------------------------------------------------------|-----------|----------|
| gem30727      | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem30727.faa            | Human     | 0        |
| gem34879      | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem34879.faa            | Human     | 0        |
| MGBC_HQ25395  | /mnt/data1/menghanliu/data/microbial_genomes/MGBC/MGBC-faa_26640_corrected/MGBC_HQ25395.faa            | Mouse     | 1        |
| gem27159      | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem27159.faa            | Human     | 0        |
| gem42201      | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem42201.faa            | Human     | 0        |
| gem17163      | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem17163.faa            | Human     | 0        |
| gem8108       | /mnt/data1/menghanliu/data/microbial_genomes/mag/gem_nayfach_etal/faa_corrected/gem8108.faa             | Human     | 0        |
| MGBC_HQ17467  | /mnt/data1/menghanliu/data/microbial_genomes/MGBC/MGBC-faa_26640_corrected/MGBC_HQ17467.faa            | Mouse     | 1        |


### 2.2.2 Genotype
Firstly, aquire the fasta files that contains the proteins of genomes of interest. The pipeline requires proteins within those .faa files needed to be named as sequence should be renamed as $${\color{blue}genomeID}$$ | $${\color{green}proteinID}$$. This step can be achieved by the `gephe_preprocess` utility command (refers to the [3. Utility Programs](#3-utility-programs) section).

[Here](https://github.com/ml3958/gephe/blob/main/html/gem42201.faa) is an example genotype input.

## 2.3 Run the Pipeline
To execute the pipeline, use the following command:
```
gephe COMMAND [Options] <metadata> <metadata_pos> <phenotype_colname> <alignment_dir> <result_dir>
```

Type `gephe -h` will print the pipeline usage information:

```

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

## 2.4 Parameters
Choosing the right parameters is crucial for optimal results. Rationale for the default values for the critical parameters are described in the [paper](https://cell.com/XXX), where we show our results are robust against choosing varying parameters i.e., `ALIGNMENT_QUERY_COVERAGE`. We encourage users to experiment with different parameter settings to identify the most robust hits that are invariant to parameter selections. 

Here are additional description on some of parameters:
- `-t, --top_perc`: top percentage (%) with maximum mutual information z-score as the phenotype-conferring proteins <default: 0.2>
- `-i, --mcl_i`: MCL inflation parameter, a larger value correspond to smaller protein ortholog groups (POG) <default: 1.4>, refers to [mcl](https://www.micans.org/mcl/)
- `-b, --pp_bc`: the minimum proportion of proteins in a given POG that must be hits of a specific protein for it to be considered homologous to the POG. <default: 0.5>
- `-f, --pog_frac`  fraction of proteins as representatice sequence during POG functional annotation   <default: 1>
- `-m, --module_n`  number of modules to generate among the POGs <default: 20>
- **Co-cluster settings:**
  - `[K_min] = 10% percentile POG count`
  - `[K_max] = 60% percentile POG count`
  - `[K_step] = 10% percentile POG count`
  - `[k_times] = 20`

# 3. Utility Programs
The pipeline includes additional utility scripts to help with:
### 3.1 gephe_preprocess
**SYNTAX:**
```
gephe_preprocess [Options] <input_dir> <output_dir> <genome_prefix>
```
**EXAMPLE:**
```
gephe_preprocess faa/ faa_corrected/ 'mygenome'
```
This will create the following files:
1) `genome.dic` – Two columns: new genome ID and corresponding original file names.
2) `mygenome[X].faa` – New faa file, where proteins are renamed as `mygenome[X]|p[Y]`.
3) `mygenome[X].proteindic` – Mapping of new protein names to original ones.

### 3.2 build_db.sh
**SYNTAX:**
```
build_db.sh <paths_to_input_files>
```
**EXAMPLE:**
```bash
build_db.sh input_path.txt
```
This program looks for a column named `filepath` from `input_path.txt` and copies the files accordingly.

### 3.3 query_protein_in_proteome.sh
**SYNTAX:**
```bash
query_protein_in_proteome.sh ${pog_proteins} ${dir_output}/${prefix_gem}.dmnd $metadata_gem  ${prefix_gem} ${dir_output} 1000000  >${prefix_gem}.out 2>${prefix_gem}.err
```

# 4. Quickstart
For a quick test, you can use the provided **motility dataset**:

To be developed....
<!-- 
```bash
git clone https://github.com/your-repo/motility-dataset.git
cd motility-dataset
python run_pipeline.py --input test_data.csv --output results/
```
-->























---
