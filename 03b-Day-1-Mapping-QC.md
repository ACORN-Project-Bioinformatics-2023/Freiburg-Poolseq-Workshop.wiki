> **Objectives**  
> * Understand the basics of mapping to a reference genome  
> * Understand how to assess mapping quality

```
# Map reads to reference genome
# You can change number of cores per job by accessing mapping.sh script.
bwa index /mnt/data/reference/Qrob_PM1N.fa &&
samtools faidx /mnt/data/reference/Qrob_PM1N.fa
```

```
parallel --verbose -j 2 \
	'bash mapping.sh {}' :::: /mnt/data/inds &&

parallel --verbose -j 2 \
	'bash bam_cleaning.sh {}' :::: /mnt/data/inds
```

```
# make list of all chromosomes & scaffolds for next step
grep 'Qrob' /mnt/data/reference/Qrob_PM1N.fa | \
 cut -c2- > /mnt/data/regions && 

# Variant calling
parallel --verbose -j 20 \
	'bash variant_calling_parallel.sh {}' :::: /mnt/data/regions
```