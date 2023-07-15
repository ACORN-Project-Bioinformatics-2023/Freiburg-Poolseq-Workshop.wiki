# File Structure

> __Objectives__
> 
>* Understand the benefits of an automated version control system.
>* Understand how to stay in sync with changes made in ACORN's Pool-Seq pipeline scripts.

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

![file_structure](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/1697ec16-f6bb-4104-bb62-d2ed74072e2b)


# Version Control with **git**

This is a quick summary of some of git's most useful features. It is based on the excellent guide provided by [software carpentry](https://swcarpentry.github.io/git-novice/).



Using git, a person can 
* record  
* document   
* share

all the changes they make to a text file (script/document etc).


***

The following is copied from software carpentry

Version control systems start with a base version of the document and then record changes you make each step of the way. You can think of it as a recording of your progress: you can rewind to start at the base document and play back each change you made, eventually arriving at your more recent version.
![versions](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/f3d7fdf6-6ac1-4285-9242-5f69ab510a01)


Once you think of changes as separate from the document itself, you can then think about “playing back” different sets of changes on the base document, ultimately resulting in different versions of that document. For example, two users can make independent sets of changes on the same document.

![play](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/7d592bfc-e333-422e-aea1-9b71b4b49e91)

Unless multiple users make changes to the same section of the document - a conflict - you can incorporate two sets of changes into the same base document.

![merge](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/a7cf63f0-12b9-41f3-bd51-b82e06e0293d)



***

Version control systems start with a base version of the document and then record changes you make each step of the way. You can think of it as a recording of your progress: you can rewind to start at the base document and play back each change you made, eventually arriving at your more recent version.

## Git is not Github !
* git is a tool for file version control
* Github.com and similar sites simply provide a server for us to host our code (and more) on the internet.
* Other websites that provide similar functionality are [gitlab.com](gitlab.com) and [bitbucket.com](bitbucket.com) 

## How to run ACORN's Pool-Seq pipeline based on the code available on github
1. Make a local copy of the code

Navigate to the online repository [https://github.com/nikostourvas/acorn_poolseq_pipeline](https://github.com/nikostourvas/acorn_poolseq_pipeline).

Click on the green "Code" button and copy the URL
![github_clone](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/5193e3f1-95e4-4403-977c-022ff183df4f)

2. Log in BOKU's server
3. Create a new folder named "ngs_training" (it can be named as you like!)
```
mkdir ngs_training
```

4. Then enter this new folder
```
cd ngs_training
```

5. Download a copy of the code
```
git clone https://github.com/nikostourvas/acorn_poolseq_pipeline.git
```

That's it!

In the future you might wonder if any new changes were incorporated to the code hosted on Github. You can quickly check for updates to the code by entering the acorn_poolseq_pipeline folder and typing:
```
git status
```

In case of no changes you will see:
> On branch singularity  
>Your branch is up to date with 'origin/singularity'.
> 
>nothing to commit, working tree clean

Otherwise, you can receive updates by typing:
```
git pull
```

## Dealing with temporary local changes
Sometimes, we would like to make a change in the scripts, for example change the number of CPU cores for an analysis. The next time that we will try to receive updates by running `git pull`, git will complain about this inconsistency. 

To allow git to download the updates we need to undo our own changes. For example, if we made a change to script_a.sh, then we should type:
```
git checkout script_a.sh
```

Afterwards, `git pull` will run without errors.




> __As Software carpentry sums it up__
> * Version control is like an unlimited ‘undo’.
> * Version control also allows many people to work in parallel.