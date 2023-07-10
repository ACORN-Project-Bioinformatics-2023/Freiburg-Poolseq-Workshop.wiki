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
md5sum /mnt/data/untrimmed_fastq/*.fastq.gz >  /mnt/data/untrimmed_fastq/hashList.txt
```

# fastqc - Quality control for raw sequences
```
# You can change number of cores per job by accessing fastqc.sh script.
bash fastqc.sh untrimmed_fastq /mnt/data
```

fastqc.sh script
```
#!/bin/bash

# Variables
READTYPE=$1 # either trimmed_fastq or untrimmed_fastq
DIRECTORY=$2 # either /mnt/data or ..results
# create output directory 
mkdir -p ../results/fastqc_$1

fastqc -t 32 -o ../results/fastqc_$1/ $2/$1/*fastq.gz
```