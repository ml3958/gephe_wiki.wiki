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
name: gephe
channels:
  - bioconda
  - conda-forge
  - defaults
  - r

dependencies:

  - _libgcc_mutex=0.1=conda_forge
  - _openmp_mutex=4.5=2_gnu
  - aria2=1.37.0=hbc8128a_2
  - bzip2=1.0.8=h4bc722e_7
  - c-ares=1.34.1=heb4867d_0
  - ca-certificates=2024.8.30=hbcca054_0
  - capnproto=1.0.2=h766bdaa_3
  - gawk=5.3.1=hcd3d067_0
  - gettext=0.22.5=he02047a_3
  - gettext-tools=0.22.5=he02047a_3
  - gmp=6.3.0=hac33072_2
  - gsl=2.7=he838d99_0
  - icu=75.1=he02047a_0
  - libasprintf=0.22.5=he8f35ee_3
  - libasprintf-devel=0.22.5=he8f35ee_3
  - libblas=3.9.0=8_openblas
  - libcblas=3.9.0=8_openblas
  - libgcc=14.1.0=h77fa898_1
  - libgcc-ng=14.1.0=h69a702a_1
  - libgettextpo=0.22.5=he02047a_3
  - libgettextpo-devel=0.22.5=he02047a_3
  - libgfortran-ng=7.5.0=h14aa051_20
  - libgfortran4=7.5.0=h14aa051_20
  - libgomp=14.1.0=h77fa898_1
  - libiconv=1.17=hd590300_2
  - libidn2=2.3.7=hd590300_0
  - libopenblas=0.3.12=pthreads_hb3c22a3_1
  - libsqlite=3.46.1=hadc24fc_0
  - libssh2=1.11.0=h0841786_0
  - libstdcxx=14.1.0=hc0a3c3a_1
  - libstdcxx-ng=14.1.0=h4852527_1
  - libunistring=0.9.10=h7f98852_0
  - libxcrypt=4.4.36=hd590300_1
  - libxml2=2.12.7=he7c6b58_4
  - libzlib=1.3.1=hb9d3cd8_2
  - mash=2.3=hc74b729_7
  - mmseqs2=15.6f452=pl5321h6a68c12_3
  - mpfr=4.2.1=h90cbb55_3
  - ncurses=6.5=he02047a_1
  - openssl=3.3.2=hb9d3cd8_0
  - perl=5.32.1=7_hd590300_perl5
  - readline=8.2=h8228510_1
  - wget=1.21.4=hda4d442_0
  - xz=5.2.6=h166bdaf_0
  - zlib=1.3.1=hb9d3cd8_2


### Prepare Input
You will need two inputs:

#### 1) Proteome fasta files
Each sequence should be renamed as `genomeID|proteinID`.
This can be automatically formatted by the `gephe_preprocess` utility program included in this method.

#### 2) Metadata (tab-delimited)
- **First column:** `taxon_oid`, a unique identifier for each taxon that matches the `genomeID` in the corresponding `.faa` file.  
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
python run_pipeline.py --input input_file --output output_dir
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
