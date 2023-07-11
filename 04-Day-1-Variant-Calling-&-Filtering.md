```bash
# make list of all chromosomes & scaffolds for next step
grep 'Qrob' /mnt/data/reference/Qrob_PM1N.fa | \
 cut -c2- > /mnt/data/regions && 

# Variant calling
parallel --verbose -j 20 \
	'bash variant_calling_parallel.sh {}' :::: /mnt/data/regions
```

```bash
# Variant calling
parallel --verbose -j 20 \
	'bash variant_calling_parallel.sh {}' :::: /mnt/data/regions &&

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