# Check file integrity

Navigate to acorn_poolseq_pipeline folder and run
```
# Check FASTQ file integrity
# Generate a hash for each file
md5sum ../data/untrimmed_fastq/*.fastq.gz >  ../data/untrimmed_fastq/hashList.txt
```