# Calculate statistics with grenedalf

We are goint to use grenedalf to estimate genetic diversity and differentiation statistics. Grenedalf is a new tool, with its [preprint](https://arxiv.org/abs/2306.11622) published in June 2023. It claims significant improvements in speed and resource use efficiency compared to the other commonly used tools which are described below. 

Three tools are commonly used in the literature:
* **POPOOLATION/POPOOLATION2**: works with (m)pileup files or sync files (pre-VCF production outputs). Does not offer whole-genome mode.
* **poolfstat**: works with sync files or VCFs. Reads the whole input into memory, which is prohibitive for large datasets.
* **NPSTAT**: works with pileup format as input.

From grenedalf's preprint:
![grenedalf](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/a4b50690-0300-41e2-892f-cc6e482677c6)

Furthermore grenedalf introduces unbiased estimators for Tajima's D and F<sub>ST</sub>. In their preprint, grenedalf's developers showcase biases in the estimators used in POPOOLATION2 for both statistics.

From grenedalf's preprint:
POPOOLATION2             |  grenedalf
:-------------------------:|:-------------------------:
![](image-2.png)  |  ![](image-3.png)

## Convert bam files to a single sync file

```bash
#!/bin/bash

mkdir -p ../results/frequencies

# declare variables
VCF=../results/VCF/Qrob_total_filter2.snp.vcf
BAM=../results/align/
OUTPUT=../results/frequencies

grenedalf sync \
    --sam-path $BAM/*Q20.markdup.bam \
    --out-dir $OUTPUT \
    --log-file $OUTPUT/grenedalf_sync_log.txt \
    --allow-file-overwriting

grenedalf frequency \
    --write-sample-counts\
    --write-sample-coverage \
    --sync-path $OUTPUT/sync.sync \
    --out-dir $OUTPUT \
    --log-file $OUTPUT/grenedalf_freq_log.txt \
    --allow-file-overwriting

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

cd ../results/frequencies

touch pool_sizes

nano pool_sizes

#input:
20
20
20
20

#save file