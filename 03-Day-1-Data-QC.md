# Check file integrity

Navigate to acorn_poolseq_pipeline folder. It should have the expected [file structure](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/wiki/01a-Day-1-File-Mangement).

Start the software container by typing:
```
singularity shell --bind /home/geneticsShare/ngs_training:/mnt /home/geneticsShare/container_images/poolseq_tools_0.1.17.sif
```

>Singularity\>

Paste the following in your terminal:
```
# Check FASTQ file integrity
# Generate a hash for each file
md5sum ../data/untrimmed_fastq/*.fastq.gz >  ../data/untrimmed_fastq/hashList.txt
```