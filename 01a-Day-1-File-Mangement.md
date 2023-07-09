# File Structure
The way to organize project files was inspired by [Marwick et al. 2018](https://www.tandfonline.com/doi/full/10.1080/00031305.2017.1375986). They propose solutions for a standard and easily recognizable way for organizing the digital materials of a research project to enable other researchers to inspect, reproduce, and extend the research.

![marwick2018-2](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/f625d971-82e5-411c-842f-eda9986d55c1)

Following this our project's file structure on the server has been based on three folders (=directories).

* data
* acorn_poolseq_pipeline (analysis)
* results

## data folder 
Raw data files are kept in the data/ directory.

## acorn_poolseq_pipeline
This folder is synced on Github.com. This allows us to keep a history and documentation for all the changes made. Furthermore, we can be sure that we share the same scripts across different servers/computers.

Contains:    

* Analysis scripts go in the this directory. Once scripts are finalized it could be useful to give the analysis scripts ascending names, for example 001-load.sh, 002-clean.sh etc.    

* A README.md file that describes the overall project and where to get started. This is also the homepage of the online repository. Therefore you might choose to make it short and clear while providing links to further instructions. For example, in the acorn_poolseq_pipeline repository a secondary "instructions.md" file contains further info on how to run the pipeline (UNDER CONSTRUCTION!)

## results
Contains:

* Data sets produced from raw data
* Analysis results and reports 

## Managing Files before executing the pipeline
The successful execution of the scripts that ingest FASTQ files produce VCF files is dependent on having the correct file structure which is displayed below. 

![file_structure](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/33cc9609-b801-4c63-9db0-47b7955b931a)

# Version Control with **git**