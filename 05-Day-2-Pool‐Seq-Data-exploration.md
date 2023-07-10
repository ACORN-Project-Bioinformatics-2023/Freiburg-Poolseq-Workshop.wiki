# Calculate statistics with grenedalf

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