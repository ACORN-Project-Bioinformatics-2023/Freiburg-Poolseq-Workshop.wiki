> **Objectives**
> * Discuss what characteristics are desirable in a script
> * Make agreements on how to format scripts within ACORN WP3
> * Introduce some of the bash functions that help ensure a script is of sound quality

# Basic discussion

In this page we will run through the basic expectations for scripts, and set some standards for the scripts that will be created for this work package. This is not a fully-fledged tutorial on how to write a script. Instead, see it as a list of requirements, tips, and tricks. The aim is to make sure that everyone who writes scripts can make sure they are legible and user-friendly, and those that haven't written the scripts in question can still easily use and understand them. A text file that outlines these 'best practices' and gives more in-depth information on how to implement them in your own scripting will be made available on the relevant drives soon after the ACORN WP3 workshop. 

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
Why is correct functioning not trivial?

Unless you have superhuman levels of reading comprehension and scripting knowledge, you will not be able to quickly inspect someone else's code and know whether it is completed, let alone functioning. It's incredibly important that you only place completed, functioning, tested scripts in the script directory. Drafts are best kept in separate directories and/or need to be **very** clearly marked as drafts. 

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

When writing a script, our goal is to make sure the computer understands **exactly** what we want from it. Using correct syntax in the correct order makes your script legible to a computer. At the same time, anyone looking at the script should be able to follow along. A user should be able to understand exactly how the input is handled, purely based on the information **within** the script. The script file should in practice contain two 'stories'. One for the computer to follow, and one for the user to follow. What is clear to a computer is not always clear to a user, so make use of comments and make use of them lots. Scripts can be entirely self-explanatory, as long as you provide enough documentation, so always add more comments than you think are necessary.

### Header lines

Here is a good way to start a script. All that you see here is directed at the user, not the computer. 

```bash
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
* What is the purpose of the script, summed up in a few (1-4) sentences? `#Comparing allele frequencies...` 
* What inputs does it take? In what format? `#INPUTS:`

### Commenting

From that same script, here is an example of how I would add documentation to lines containing code. I give a brief description of what each line is there for. Tomorrow we will have a closer look at the script this has come from.

```bash
OUTDIR=$(dirname ${POOL_VCF})/Outputs_Analysis_X #Output files are placed in a subdirectory of my input file's location (POOL_VCF being my input file). 
mkdir -p ${OUTDIR} #Makes sure that the output directory is created. -p checks whether the directory already exists.
```

###Defining variables

So far, all of the measures for legibility have been constrained to `#comment lines`. Another very important thing we can do to keep our code legible is to call variables. If your code refers to the same numeric values, files, directory names, etc. etc. multiple times, it is worthwhile to assign them to a variable. This is done quite simply:
```bash
MY_VARIABLE=path/to/some/file.txt
```
Or perhaps as simply as:
```bash
MY_FILTER_THRESHOLD=17.6
```
Note that it's not necessary to write your variable as all caps. It's a habit I got into and I find that it helps spot my variables when I display my script in the terminal.

When you wish to call upon a variable simply use the ${} syntax. Here is an example:

```bash
bcftools view ${MY_VARIABLE}
```
Of course, make sure that your variable name is a little more descriptive than `MY_VARIABLE`. 

If you like, you can quickly create a file in your terminal using `nano` and pasting the following script. Make sure you save your file with a '.sh' extension at the end!

```
#!/bin/bash

EXAMPLE_TO_PRINT="I hope no-one ever takes this fantastic 'THE MUPPETS' mug away from me" #assign a random string to a variable.
ANOTHER_EXAMPLE=42 #Assign a numeric value to a different variable

echo ${EXAMPLE_TO_PRINT} #Make the variable containing a string appear on the user's screen
echo ${ANOTHER_EXAMPLE} #Make the variable containing a numeric value appear on the user's screen
```

now simply run this script in the command line using `bash (YOUR_FILENAME)`.

### White space and line breaks

Consecutive lines of code can have a similar purpose. It's useful to divide your script up with white space whenever you move on to a different 'task' that your script needs to perform. The example above already does this; the lines in which I specify variables (`EXAMPLE_TO_PRINT= ...`) is seperated from the lines in which I print information (`echo ...`). If lines do not have a similar purpose, seperate them visually. 

One last tool to increase the legibility of your scripts is to add line breaks. When you call upon a tool, often all inputs, outputs, and options are specified on one line. This can get pretty difficult to read. 

```
grenedalf fst --window-type sliding --window-sliding-width 1000 --method unbiased-nei --pool-sizes $OUTPUT/pool_sizes --filter-sample-min-count 8 --filter-sample-max-coverage 5000 --filter-sample-min-coverage 50 --filter-total-only-biallelic-snps --sync-path $OUTPUT/sync.sync --out-dir $OUTPUT --log-file $OUTPUT/grenedalf_fst_log.txt --allow-file-overwriting
```

Horrible, right?

Now try this:
```
grenedalf fst \
    --window-type sliding \
    --window-sliding-width 1000 \
    --method unbiased-nei \
    --pool-sizes $OUTPUT/pool_sizes \
    --filter-sample-min-count 8 \
    --filter-sample-max-coverage 5000 \
    --filter-sample-min-coverage 50 \
    --filter-total-only-biallelic-snps \
    --sync-path $OUTPUT/sync.sync \
    --out-dir $OUTPUT \
    --log-file $OUTPUT/grenedalf_fst_log.txt \
    --allow-file-overwriting
```

This is all possible thanks to the backslash `\`. The backslash tells the script to keep reading on the next line as if there was no whitespace. The fact that your script coninues on the next line is purely visual. This is much easier to edit. 

![Slash explaining slash](https://pbs.twimg.com/media/EM5ixzoW4AQVs2h.jpg)

## Limiting the amount of editing

'If it ain't broke don't fix it' is definitely a wise mantra for shared scripts. If you wish to simply inspect a script to get some information about its function or the type of input you need to prepare, please use a text **viewer**, like `less`, and not a text **editor**, such as `nano`. This decreases the chance of small, accidental deletions that can cause a script to malfunction.

But wait! This tutorial is about **writing** scripts, not **viewing** them! In the first place, it's important to make editing easy by highlighting areas of your code that may need to be adjusted later with `#comments`, clear `${VARIABLE_NAMES}` and whitespace. 

```
Some=random/code
Some more($(random)) code -I Had-to-come-up-with


VARIABLE_I_MIGHT_CHANGE=68 #Change this variable if needed


More_Funny=Jokes/ThatLookLike.code
````

It is important to limit the number of reasons for a person to open up and edit your script. Luckily there is a way to influence the most important variables in your script from the command line. This can be done by defining and passing on arguments. This functionality allows you to assign a value, file path, string, directory path, etc. etc. to a variable within your script directly from the command line. No need to open and edit the script. 

The command line syntax for running a bash script becomes:
```
bash My_Script.sh ARGUMENT_1 ARGUMENT_2 ...
```
Note: create as many arguments as you like, but this can become tedious later on.

Now, every time a user runs a script, they need to specify the arguments. But what happens to these arguments?

Let's say we have two arguments that we would like to intercept from the command line. 
* The first one is a path to an input file: `my_data/vcfs/nonsense.vcf`
* The second one is a threshold for filtering: `42`

In the command line this looks like
```
bash my_script.sh my_data/vcfs/nonsense.vcf 42
```

Within the script, we intercept the arguments using the `$1` `$2` syntax. When the script encounters `$1`, it looks for the first argument in the command line. When it encounters `$2`, it looks for the second argument and so on. In the script this would look a little something like this:

```
INPUT_VCF=$1 #Intercept the location of the input .vcf file from the command line and assign it to a variable
FILTER_THRESHOLD=$2 #Intercept the value for the filtering threshold and assign it to a variable.
```

You might be tempted to simply call upon `$1` in your script anytime you want to refer to the input VCF. This can become very difficult to read, however. What is this `$1` refering to? By assigning it to a clearly named variable first, we can avoid this confusion. 

## Data handling

We just finished discussing how a well-written script handles input. That leaves intermediate files and outputs. A script can't just dump files wherever it pleases. Outputs are important, so it's best to have them in a convenient place right away. It's perfectly fine to define an output directory directly in the script. Especially when you don't expect to run the script often. Another option is to create the output directory in the script itself, based on the filepath to your input data. Anything goes, as long as it is **traceable**. Under no circumstance should a script just place files in the directory it happens to be run in. The naming of your output should also be standardised and should be defined in the script itself. Don't accept a script that simply outputs `output.vcf` and then expects you to manually change the name afterwards to clarify what output it is. Preferably, modify the name of the input file within your script. 

That leaves intermediate files. Ideally, a script does not produce any intermediate output. Of course, if you can perform meaningful sanity or QC checks on intermediate files, you can output them. In most cases however, intermediate files are simply 'there'. You can prevent some intermediate files by piping output of one programme directly to another as input using `|`. Sometimes this is not practical (for instance when combining multiple vcf files) and it can lead to some tough-to-read code. A better option is to make use of temporary directories. Most virtual machines will have such a directory. In our case you can call on it through `/tmp`. It is periodically cleared (not while scripts are running), which means you don't have to worry about leaving stray files around. You can simply place files in the `/tmp` directory and call upon them like you would with any other directory. 

```
vcftools --gzvcf Some_Vcf_That_You_Feel_Like_Processing --remove-indels --out /tmp/Some_Vcf_Without_Indels.vcf

bcftools query -l /tmp/Some_Vcf_Without_Indels.vcf > my_outdirectory/outputfile.vcf #Look at how terrible that output name is!
```


## What about the wants?

We will hopefully cover some of that tomorrow.