# Basic discussion

In this page we will run through the basic expectations for scripts, and set some standards for the scripts that will be created for this work package. This is not a fully-fledged tutorial on how to write a script. Instead, see it as a list of requirements, tips, and tricks. The aim is to make sure that everyone who writes scripts can make sure they are legible and user-friendly, and those that haven't written the scripts in question can still easily use and understand them.

## What makes a bash script 'good'?

### Needs
* Functions correctly (Why is this **not** trivial?)
* Gives reproducible results
* Is written in a way that is legible to **humans** as much as it is to **computers**
* Requires very limited editing by the user
* Handles data correctly and consistently

### Wants
* Outputs graphics rather than intermediate datafiles
* Is efficient

# Practical considerations for collaborations

## Functional scripts

Did you think I forgot about the cliffhanger in my bullet-point list? 
Why is correct functioning not trivial? Unless you have superhuman levels of reading comprehension and scripting knowledge, you will not be able to quickly inspect someone else's code and know whether it is completed, let alone functioning. It's incredibly important that you only place completed, functioning, tested scripts in the script directory. Drafts are best kept in separate directories and/or need to be **very** clearly marked as drafts. 

Further quick mentions regarding fuctionality of scripts:
* Make sure you include the shebang statement at the top of your script `#!/bin/bash`
* Make sure you format your file as a '.sh' file, to show to others that it is an executable file.

## Reproducible scripts

There are several things that determine whether a script is reproducible. We will be coming back to reproducibility several times throughout this tutorial. For now, here are three important things to remember about reproducibility:

**Every step from input to output needs to be traceable.** 
At no point should the script stop to take human inputs.

**All inputs that the script accepts should be clearly defined.**

**Outputs need to be final products.** 
They should not need manual tweeking before they can be used in the next data processing step or analysis. If such changes are necessary they need to be documented.

## Human-readable scripts

We need the computer to understand very well what we want from it. This means the script needs to be legible for the computer. At the same time, anyone looking at the script should be able to follow along how the input is handled **within** the script. Scripts can be entirely self-explanatory when you provide enough documentation. Always add more comments than you think are necessary. The file should in practice contain two 'stories'. One for the computer to follow, and one for the user to follow.

### Header lines

Here is a good way to start a script. All that you see here is directed at the user, not the computer. 

```
#!/bin/bash

#Lars Littmann
#26.06.2023
#Comparing allele frequencies of a population determined from pool sequencing data with allele frequencies determined from 
#sequences of individuals of a population by linear regression of the allele frequencies

#INPUTS:
#1.Hard-filtered VCF created from pool-sequencing data. No need for read depth filtering, the script does this. 
#Unpruned data. The relevant pool needs to be specified by modifying this script.
#2.Hard-filtered VCF created from individual-sequencing data. Should contain at least 20 individuals that can be compared against one pool. 
#No need for Read depth filtering or pruning.
#3.A numeric value for the threshold of minimum read depth per individual
#4.A numeric value for the threshold of minimum cumulative read depth of the pool
```

Breaking it down, here is the information that we should include in any ACORN scripts:
* Who is responsible for the script? `#Lars Littmann`
* When was it started? `#26.06.2023`
* What is the purpose of the script? `#Comparing allele frequencies...`
* What inputs does it take? In what format? `#INPUTS:`

### Commenting

From that same script, here is an example of how I would add documentation. I give a brief description of what each line does. Tomorrow we will have a closer look at the script this has come from.

```
OUTDIR=$(dirname ${POOL_VCF})/Outputs_Analysis_X #Output files are placed in a subdirectory of my input file's location (POOL_VCF being my input file). 
mkdir -p ${OUTDIR} #Makes sure that the output directory is created. -p checks whether the directory already exists.
```

###Defining variables

So far, all of the measures for legibility have been constrained to `#comment lines`. Another very important thing we can do to keep our code legible is to call variables. If your code refers to the same variable, files, directory names, etc. etc. multiple times, it is worthwhile to assign them to a variable. This is done quite simply:
```
MY_VARIABLE=path/to/some/file.txt
```
Or perhaps as simply as:
```
MY_FILTER_THRESHOLD=17.6
```
Note that it's not necessary to write your variable as all caps. It's a habit I got into and I find that it helps spot my variables when I display my script in the terminal.

When you wish to call upon a variable simply use the following syntax:

```
bcftools view ${MY_VARIABLE}
```
Of course, make sure that your variable name is a little more descriptive than `MY_VARIABLE`. 

## Limiting the amount of editing

Simple rule: if the user needs to open and edit the '.sh' file whenever they want to run it, it's a poorly written script (it's really a pet peeve of mine). 