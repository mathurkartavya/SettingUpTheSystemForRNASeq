# SettingUpTheSystemForRNASeq

## Creating a conda environment

conda create -n bioinfo -c conda-forge python=3.9 pandas numpy

conda config --env --add channels bioconda

## Activating a conda environment

conda activate bioinfo

## Installing bioinformatics tools

conda install fastqc

conda install bioconda::trim-galore

conda install bioconda::samtools

conda install bioconda::star

conda install hisat2

conda install multiqc

sudo apt install seqkit
