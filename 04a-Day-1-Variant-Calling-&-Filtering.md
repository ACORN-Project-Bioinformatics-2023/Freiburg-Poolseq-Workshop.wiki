# Call Variants

Here we will use again the trick we learnt in the previous tutorial on how to split our work into multiple CPU cores. Specifically we will call variants in each chromosome (and scaffold) in parallel.

```bash
# make list of all chromosomes & scaffolds for next step
grep 'Qrob' /mnt/data/reference/Qrob_PM1N.fa | \
 cut -c2- > /mnt/data/regions && 

# Variant calling
parallel --verbose -j 20 \
	'bash variant_calling_parallel.sh {}' :::: /mnt/data/regions
```

Let's have a look at our variant calling script which uses [VarScan](https://github.com/dkoboldt/varscan).

Here we make an initial run to call SNPs and then a second less stringent run to call INDELS. When the script finishes we should have multiple VCF files (for each chromosome and scaffold) containing SNPs or INDELS.

```bash
#!/bin/bash

# create output directory
mkdir -p ../results/VCF

# declare variables
DATA=../results/align
RESULTS=../results/VCF
REF=/mnt/data/reference/Qrob_PM1N.fa
REGION=$1
	
samtools mpileup -B -q 1 -r $REGION -f $REF $DATA/*.sort.Q20.markdup.bam \
    > $RESULTS/$REGION.mpileup

java -jar /usr/share/java/varscan.jar mpileup2snp $RESULTS/$REGION.mpileup \
	--vcf-sample-list inds \
	--min-coverage 8 --min-var-freq 0.0055 --p-value 0.05 \
	--output-vcf 1 > $RESULTS/$REGION.varScan.snp.vcf

java -jar /usr/share/java/varscan.jar mpileup2indel $RESULTS/$REGION.mpileup \
	--vcf-sample-list inds \
	--min-coverage 8 --min-var-freq 0.0055 --p-value 0.1 \
	--output-vcf 1 > $RESULTS/$REGION.varScan.indel.vcf

rm $RESULTS/$REGION.mpileup
```

# Variant aggregation and filtering

Here we utilize three small scripts to aggregate variants and filter them. We could combine these three scripts into one larger script. However the tools used in each script require different levels of CPU resources, hence having them separate allows a more refined use of resources in HPC servers\*

>\* Large HPC servers require the user to explicitly declare how many CPU cores and gigabytes of RAM they are going to use for their scripts. Declaring more resources than necessary might lead to 

```bash
# Merge the multiple small VCF files that were produced in the previous step
# into one large VCF
bash vcf_merge.sh &&

# Filter SNPs detected close to INDELs, as suggested by VarScan manual
bash snp_indel_rm.sh &&

# Filter out multi-allelic SNPs
bash vcf_biallelic.sh
```


Run MultiQC one last time to prepare a final report
```bash
# Create a unified final report with MultiQC
multiqc --force ../results -o ../results
```