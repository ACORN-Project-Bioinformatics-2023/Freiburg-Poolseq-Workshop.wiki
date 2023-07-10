> __Objectives__  
> * Learn how to check file integrity
> * Visualize read quality  
> * Improve/Salvage samples with Quality filters and trimmed reads

# Check file integrity

Navigate to "acorn_poolseq_pipeline" folder.

Start the software container by typing:
```bash
singularity shell --bind /home/geneticsShare/ngs_training:/mnt /home/geneticsShare/container_images/poolseq_tools_0.1.17.sif
```

>Singularity\>

Paste the following in your terminal:
```bash
# Check FASTQ file integrity
# Generate a hash for each file
md5sum /mnt/data/untrimmed_fastq/*.fastq.gz >  /mnt/data/untrimmed_fastq/hashList.txt
```

The MD5 hash functions as a compact digital fingerprint of a file. As with all such hashing algorithms, there is theoretically an unlimited number of files that will have any given MD5 hash. However, it is very unlikely that any two non-identical files in the real world will have the same MD5 hash.

md5sum is used to verify the integrity of files, as virtually any change to a file will cause its MD5 hash to change. Most commonly, md5sum is used to verify that a file has not changed as a result of a faulty file transfer, a disk error or non-malicious meddling. 

Now let's have a look at our produced file:
```bash
cat /mnt/data/untrimmed_fastq/hashList.txt
```

> 7b3697d8377f17b3e57d7a3c64652add  /mnt/data/untrimmed_fastq/54977_ID1593_8-209-Tube_S1_L001_R1_001.fastq.gz

> 543bfc72a8d6a3d70e2bac81c21b4c0c  /mnt/data/untrimmed_fastq/54977_ID1593_8-209-Tube_S1_L001_R2_001.fastq.gz

> 6d8d188d6a1ca518915634aa8828720e  /mnt/data/untrimmed_fastq/54978_ID1593_9-220-Tube_S1_L001_R1_001.fastq.gz

> c55e0da6890bc70fdc1edca0a46da926  /mnt/data/untrimmed_fastq/54978_ID1593_9-220-Tube_S1_L001_R2_001.fastq.gz

We can compare the alphanumeric values (hashes) we received for each file between different machines to ensure file integrity. 

# fastqc - Quality control for raw sequences

```bash
# You can change number of cores per job by accessing fastqc.sh script.
bash fastqc.sh untrimmed_fastq /mnt/data
```

fastqc.sh script (provided for reference, no action needed)
```bash
#!/bin/bash

# Variables
READTYPE=$1 # either trimmed_fastq or untrimmed_fastq
DIRECTORY=$2 # either /mnt/data or ..results
# create output directory 
mkdir -p ../results/fastqc_$1

# run fastqc
# edit number of cores used with the "-t" option
fastqc -t 32 -o ../results/fastqc_$1/ $2/$1/*fastq.gz
```

## Understanding FASTQ file QC results

FastQC produces a separate report for each analyzed sample. 
When analyzing multiple samples, the number of reports to look through can become overwhelming quite fast.
To mitigate this, we will run MultiQC which aggregates the results from all FastQC reports.

```bash
# Create a unified report with MultiQC
multiqc ../results -o ../results
```
### Sequence Quality histograms
The y-axis on the graph shows the quality scores. The higher the score, the better the base call. The background of the graph divides the y axis into very good quality calls (green), calls of reasonable quality (orange), and calls of poor quality (red). The quality of calls on most platforms will degrade as the run progresses, so it is common to see base calls falling into the orange area towards the end of a read.

![fastqc_quality_hist](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/1e9875a1-770d-4253-b0fc-27774c93207f)

###  Per Sequence Quality Scores

The per sequence quality score report allows you to see if a subset of your sequences have universally low quality values. It is often the case that a subset of sequences will have universally poor quality, however these should represent only a small percentage of the total sequences.
![Per Sequence Quality Scores](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/79222f0a-93ad-480c-afe9-f05bd43525c3)

### Per Base Sequence Content 

To enable multiple samples to be shown in a single plot, the base composition data is shown as a heatmap. The colours represent the balance between the four bases: an even distribution should give an even muddy brown colour. Hover over the plot to see the percentage of the four bases under the cursor.

Per Base Sequence Content plots out the proportion of each base position in a file for which each of the four normal DNA bases has been called.

In a random library you would expect that there would be little to no difference between the different bases of a sequence run, so the lines in this plot should run parallel with each other. The relative amount of each base should reflect the overall amount of these bases in your genome, but in any case they should not be hugely imbalanced from each other.

It's worth noting that some types of library will always produce biased sequence composition, normally at the start of the read. Libraries produced by priming using random hexamers (including nearly all RNA-Seq libraries) and those which were fragmented using transposases inherit an intrinsic bias in the positions at which reads start. This bias does not concern an absolute sequence, but instead provides enrichement of a number of different K-mers at the 5' end of the reads. Whilst this is a true technical bias, it isn't something which can be corrected by trimming and in most cases doesn't seem to adversely affect the downstream analysis.
![Per Base Sequence Content _Heatmap](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/2e6537b2-f7bc-44ba-b7ae-6f8c463f9c72)
![Per Base Sequence Content ](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/3eee8bf5-3086-4192-b466-b2798ed7297a)

### Per Base Sequence Content 
This module measures the GC content across the whole length of each sequence in a file and compares it to a modelled normal distribution of GC content.

In a normal random library you would expect to see a roughly normal distribution of GC content where the central peak corresponds to the overall GC content of the underlying genome. Since we don't know the the GC content of the genome the modal GC content is calculated from the observed data and used to build a reference distribution.

An unusually shaped distribution could indicate a contaminated library or some other kinds of biased subset. A normal distribution which is shifted indicates some systematic bias which is independent of base position. If there is a systematic bias which creates a shifted normal distribution then this won't be flagged as an error by the module since it doesn't know what your genome's GC content should be.

![Per Sequence GC Content](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/61941e69-d0fe-4841-9ced-29bd2fd05b3a)

### Per Base N Content
If a sequencer is unable to make a base call with sufficient confidence then it will normally substitute an N rather than a conventional base call. This graph shows the percentage of base calls at each position for which an N was called.

It's not unusual to see a very low proportion of Ns appearing in a sequence, especially nearer the end of a sequence. However, if this proportion rises above a few percent it suggests that the analysis pipeline was unable to interpret the data well enough to make valid base calls.
![Per Base N Content](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/35c02cf3-b28e-4313-bcf2-a8d5e48173a5)

### Sequence Length Distribution
Some high throughput sequencers generate sequence fragments of uniform length, but others can contain reads of wildly varying lengths. Even within uniform length libraries some pipelines will trim sequences to remove poor quality base calls from the end.

This module generates a graph showing the distribution of fragment sizes in the file which was analysed.
In many cases this will produce a simple graph showing a peak only at one size, but for variable length FastQ files this will show the relative amounts of each different size of sequence fragment.
Warning

This module will raise a warning if all sequences are not the same length.
![Sequence Length Distribution](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/0334ff21-7c6c-4b94-8138-008c77ca4be8)

### Sequence Duplication Levels 
In a diverse library most sequences will occur only once in the final set. A low level of duplication may indicate a very high level of coverage of the target sequence, but a high level of duplication is more likely to indicate some kind of enrichment bias (eg PCR over amplification). This graph shows the degree of duplication for every sequence in a library: the relative number of sequences with different degrees of duplication.

Only sequences which first appear in the first 100,000 sequences in each file are analysed. This should be enough to get a good impression for the duplication levels in the whole file. Each sequence is tracked to the end of the file to give a representative count of the overall duplication level.

The duplication detection requires an exact sequence match over the whole length of the sequence. Any reads over 75bp in length are truncated to 50bp for this analysis.

In a properly diverse library most sequences should fall into the far left of the plot in both the red and blue lines. A general level of enrichment, indicating broad oversequencing in the library will tend to flatten the lines, lowering the low end and generally raising other categories. More specific enrichments of subsets, or the presence of low complexity contaminants will tend to produce spikes towards the right of the plot.

![Sequence Duplication Levels](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/3f8131f4-feba-470a-94b0-3eb85b7b8277)

### Overrepresented sequences
A normal high-throughput library will contain a diverse set of sequences, with no individual sequence making up a tiny fraction of the whole. Finding that a single sequence is very overrepresented in the set either means that it is highly biologically significant, or indicates that the library is contaminated, or not as diverse as you expected.

FastQC lists all of the sequences which make up more than 0.1% of the total. 
_Caveat_:To conserve memory only sequences which appear in the first 100,000 sequences are tracked to the end of the file. It is therefore possible that a sequence which is overrepresented but doesn't appear at the start of the file for some reason could be missed by this module.

### Adapter Content
Note that only samples with ≥ 0.1% adapter contamination are shown.

There may be several lines per sample, as one is shown for each adapter detected in the file.

The plot shows a cumulative percentage count of the proportion of your library which has seen each of the adapter sequences at each position. Once a sequence has been seen in a read it is counted as being present right through to the end of the read so the percentages you see will only increase as the read length goes on.

![adapter_content](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/aa6d69d4-96e1-4269-8d6b-c8381dcd22bb)

### Status Checks
Status for each FastQC section showing whether results seem entirely normal (green), slightly abnormal (orange) or very unusual (red).
![status_check](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/ab30b818-306d-44b9-8767-82ae119d5edd)

## Trimming FASTQ files
After observing the raw FASTQ file quality statistics, it is time to trim them in order to improve the quality of downstream analyses.

Here we also introduce one cool feature! Server platforms usually offer a high number of available CPU cores. Hence, it is worth trying to split our work among multiple cores. In the following example we will trim our FASTQ files with the software Trimmomatic. Our trick will be that each sample will be analyzed in parallel utilizing the available CPU cores.

```bash
# make list of samples to allow for parallel analysis of multiple samples
for i in /mnt/data/untrimmed_fastq/*_R1_001.fastq.gz
do
	echo $(basename ${i%_R*})
done > /mnt/data/inds &&

# Trimmomatic - filter out bad reads or bad parts of a read
# You can change number of cores per job by accessing trimmomatic_parallel.sh script.
# For example you can set trimmomatic to use 4 cores. 
# ATTN: So if you ask parallel to run 2 jobs concurrently, you need 2 x 4 = 8 cores.
parallel --verbose -j 2 \
	'bash trimmomatic_parallel.sh {}' :::: /mnt/data/inds &&
```

trimmomatic script (for reference - no action necessary)
```bash
#!/bin/bash

# create output directory
mkdir -p ../results/trimmed_fastq

# variables
IND=$1
UNTRIMMED=/mnt/data/untrimmed_fastq/
TRIMMED=../results/trimmed_fastq/
ADAPTER=/mnt/data/adapters/TruSeq3-PE-2.fa

java -jar /usr/share/java/trimmomatic-0.39.jar PE \
	${UNTRIMMED}${IND}_R1_001.fastq.gz ${UNTRIMMED}${IND}_R2_001.fastq.gz \
        ${TRIMMED}${IND}_1.trim.fastq.gz ${TRIMMED}${IND}_1un.trim.fastq.gz \
        ${TRIMMED}${IND}_2.trim.fastq.gz ${TRIMMED}${IND}_2un.trim.fastq.gz \
        ILLUMINACLIP:${ADAPTER}:2:40:15 \
        SLIDINGWINDOW:4:20 \
        MINLEN:25 \ 
	-threads 16 \
        2> ${TRIMMED}trim_out.log
```

## Trimming FASTQ files
After observing the raw FASTQ file quality statistics, it is time to trim them in order to improve the quality of downstream analyses.

Here we also introduce one cool feature! Server platforms usually offer a high number of available CPU cores. Hence, it is worth trying to split our work among multiple cores. In the following example we will trim our FASTQ files with the software Trimmomatic. Our trick will be that each sample will be analyzed in parallel utilizing the available CPU cores.

```bash
# make list of samples to allow for parallel analysis of multiple samples
for i in /mnt/data/untrimmed_fastq/*_R1_001.fastq.gz
do
	echo $(basename ${i%_R*})
done > /mnt/data/inds &&

# Trimmomatic - filter out bad reads or bad parts of a read
# You can change number of cores per job by accessing trimmomatic_parallel.sh script.
# For example you can set trimmomatic to use 4 cores. 
# ATTN: So if you ask parallel to run 2 jobs concurrently, you need 2 x 4 = 8 cores.
parallel --verbose -j 2 \
	'bash trimmomatic_parallel.sh {}' :::: /mnt/data/inds
```

trimmomatic script (for reference - no action necessary)
```bash
#!/bin/bash

# create output directory
mkdir -p ../results/trimmed_fastq

# variables
IND=$1
UNTRIMMED=/mnt/data/untrimmed_fastq/
TRIMMED=../results/trimmed_fastq/
ADAPTER=/mnt/data/adapters/TruSeq3-PE-2.fa

java -jar /usr/share/java/trimmomatic-0.39.jar PE \
	${UNTRIMMED}${IND}_R1_001.fastq.gz ${UNTRIMMED}${IND}_R2_001.fastq.gz \
        ${TRIMMED}${IND}_1.trim.fastq.gz ${TRIMMED}${IND}_1un.trim.fastq.gz \
        ${TRIMMED}${IND}_2.trim.fastq.gz ${TRIMMED}${IND}_2un.trim.fastq.gz \
        ILLUMINACLIP:${ADAPTER}:2:40:15 \
        SLIDINGWINDOW:4:20 \
        MINLEN:25 \ 
	-threads 16 \
        2> ${TRIMMED}trim_out.log
```

### Trimmomatic options
from Trimmomatic help

* **ILLUMINACLIP**:\<fastaWithAdaptersEtc\>:\<seed mismatches\>:\<palindrome clip threshold\>:\<simple clip threshold\>

    * fastaWithAdaptersEtc: specifies the path to a fasta file containing all the adapters, PCR sequences etc. The naming of the various sequences within this file determines how they are used. See below.
    * seedMismatches: specifies the maximum mismatch count which will still allow a full match to be performed
    * palindromeClipThreshold: specifies how accurate the match between the two 'adapter ligated' reads must be for PE palindrome read alignment.
    * simpleClipThreshold: specifies how accurate the match between any adapter etc. sequence must be against a read.

* **SLIDINGWINDOW**:\<windowSize\>:\<requiredQuality\> 
	
    * windowSize: specifies the number of bases to average across
    * requiredQuality: specifies the average quality required.

* **MINLEN**:\<length\>
	* length: Specifies the minimum length of reads to be kept.

___Trimming occurs in the order which the steps are specified on the command line. It is recommended in most cases that adapter clipping, if required, is done as early as possible.___

Finally let's run fastqc again to assess our trimmed files
```bash
# fastqc again - Quality control for trimmed sequences
# You can change number of cores per job by accessing fastqc.sh script.
bash fastqc.sh trimmed_fastq ../results &&

# Create a unified report with MultiQC
multiqc ../results -o ../results &&
```

For a discussion of optimal trimming strategies, see [MacManes, 2014](http://journal.frontiersin.org/Journal/10.3389/fgene.2014.00013/abstract)

> ***Extra activity***   

> Check line 5 of running trimmomatic. What is '&&' used for? 

> '&&' ensures that the next script will run only if the previous one finished successfully.