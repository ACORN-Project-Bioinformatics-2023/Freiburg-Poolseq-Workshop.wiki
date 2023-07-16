> **Objectives**  
> * Understand the basics of mapping to a reference genome  
> * Understand how to assess mapping quality  
> * Learn how to visualize an alignment

# Map reads to reference genome

## Preparatory step: Genome indexing

Index the reference genome so that we can randomly access it quickly

```bash
# You can change number of cores per job by accessing mapping.sh script.
bwa index /mnt/data/reference/Qrob_PM1N.fa &&
samtools faidx /mnt/data/reference/Qrob_PM1N.fa
```

## Mapping and Filtering
```bash
parallel --verbose -j 2 \
	'bash mapping.sh {}' :::: /mnt/data/inds &&

parallel --verbose -j 2 \
	'bash bam_cleaning.sh {}' :::: /mnt/data/inds
```


### Mapping script (for reference)

In this script we use the software bwa to align our reads with the 
reference genome. 

```bash
#!/bin/bash

# create output directory
mkdir -p ../results/align

# reference genome
REF=/mnt/data/reference/Qrob_PM1N.fa

# declare variables
IND=${1}
FORWARD=../results/trimmed_fastq/${IND}_1.trim.fastq.gz
REVERSE=../results/trimmed_fastq/${IND}_2.trim.fastq.gz
RG="@RG\tID:${IND}\tPL:Illumina\tSM:${IND}"
OUTPUT=../results/align/${IND}

# then align, 
# -t how many cores to use PER SAMPLE
bwa mem -R ${RG} -M -t 16 ${REF} ${FORWARD} ${REVERSE} > ${OUTPUT}.raw.sam

# -@ how many cores to use PER SAMPLE
samtools view -@ 16 -b ${OUTPUT}.raw.sam > ${OUTPUT}.raw.bam
rm ${OUTPUT}.raw.sam
# sort reads in the BAM according to their names so that pairs are placed one below the other
samtools sort -n -@ 16 ${OUTPUT}.raw.bam > ${OUTPUT}.name.sort.bam
rm ${OUTPUT}.raw.bam
# fix read-mates so that they both have the same sets of attributesfor the subsequent preprocessing
samtools fixmate -m ${OUTPUT}.name.sort.bam ${OUTPUT}.fixmate.sort.bam
# gather statistics
samtools flagstat ${OUTPUT}.fixmate.sort.bam > ${OUTPUT}.sort.flagstat
```

### BAM file cleaning script (for reference)

Here we filter for quality, remove duplicates, and sort.

```bash
#!/bin/bash

# declare variables
IND=${1}
OUTPUT=../results/align/${IND}

# Re-sort the reads according to their genomic coordinates
samtools sort -@ 16 ${OUTPUT}.fixmate.sort.bam > ${OUTPUT}.fixmate.newsort.bam
rm ${OUTPUT}*.sort.bam
# Quality filter 
samtools view -@ 16 -bh -q 20 ${OUTPUT}.fixmate.newsort.bam > ${OUTPUT}.sort.Q20.bam
# mark (and remove) the duplicate reads as variant callers take this information into account
# here we don't use 'samtools rmdup' as it is no longer maintained. 
# 'markdup -r' should achieve the same as 'rmdup'
samtools markdup -r -s -@ 16 ${OUTPUT}.sort.Q20.bam ${OUTPUT}.sort.Q20.markdup.bam
# index
samtools index -@ 16 ${OUTPUT}.sort.Q20.markdup.bam
# gather stats
samtools flagstat ${OUTPUT}.sort.Q20.markdup.bam > ${OUTPUT}.sort.Q20.markdup.flagstat
samtools idxstats ${OUTPUT}.sort.Q20.markdup.bam > ${OUTPUT}.sort.Q20.markdup.idxstat
samtools stats -@ 16 ${OUTPUT}.sort.Q20.markdup.bam > ${OUTPUT}.sort.Q20.markdup.stats
    # the following is extremely IO intensive - find alternative
#samtools depth -@ 16 -aa ${OUTPUT}.sort.Q20.markdup.bam > ${OUTPUT}.sort.Q20.markdup.depth

# remove unnecessary files
rm ${OUTPUT}.sort.Q20.bam
```
## Duplicate reads 
Illumina-type sequences produce two types of duplicates (see [Popoolation1 guidelines](https://www.kofler.or.at/bioinformatic/wp-content/uploads/2018/07/pooledAnalysis_part1.pdf)):

- **PCR duplicates**: These occur when a PCR amplification step is conducted prior to sequencing. Usually this step is skipped when 
starting DNA concentration if high enough.

- **Optical duplicates**: These are inherent to the sequencing technology. The occur when a sequencing cluster is mistakingly 
identified as two clusters.

Proper handling of duplicate reads is especially important in Pool-Seq experiments as allele frequency estimates are based on allele count. E.g. the duplicate reads of an individual within a pool can skew population allele frequencies.

## Visual alignment check

```bash
samtools tview \
	../results/align/54977_ID1593_8-209-Tube_S1_L001.sort.Q20.markdup.bam \
	/mnt/data/reference/Qrob_PM1N.fa
```

- left and right arrows scroll
- q to quit
- CTRL-h and CTRL-l do “big” scrolls
- Typing g allows you to go to a specific location, in this format chromosome:location. 