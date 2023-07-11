> **Objectives**  
> * Understand the basics of mapping to a reference genome  
> * Understand how to assess mapping quality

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


Mapping script (for reference)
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

# then align, filter for quality, remove duplicates, and sort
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

BAM cleaning script (for reference)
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
# mark the duplicate reads as variant callers take this information into account
# here we don't use 'samtools rmdup' as it is no longer recommended to remove duplicates
# marking the duplicates is enough
samtools markdup -@ 16 ${OUTPUT}.sort.Q20.bam ${OUTPUT}.sort.Q20.markdup.bam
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


```bash
# make list of all chromosomes & scaffolds for next step
grep 'Qrob' /mnt/data/reference/Qrob_PM1N.fa | \
 cut -c2- > /mnt/data/regions && 

# Variant calling
parallel --verbose -j 20 \
	'bash variant_calling_parallel.sh {}' :::: /mnt/data/regions
```