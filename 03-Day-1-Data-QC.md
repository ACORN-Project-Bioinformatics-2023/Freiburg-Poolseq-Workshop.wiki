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

The MD5 hash functions as a compact digital fingerprint of a file. As with all such hashing algorithms, there is theoretically an unlimited number of files that will have any given MD5 hash. However, it is very unlikely that any two non-identical files in the real world will have the same MD5 hash.

md5sum is used to verify the integrity of files, as virtually any change to a file will cause its MD5 hash to change. Most commonly, md5sum is used to verify that a file has not changed as a result of a faulty file transfer, a disk error or non-malicious meddling. 

Now let's have a look at our produced file:
```
cat /mnt/data/untrimmed_fastq/hashList.txt
```

> 7b3697d8377f17b3e57d7a3c64652add  /mnt/data/untrimmed_fastq/54977_ID1593_8-209-Tube_S1_L001_R1_001.fastq.gz

> 543bfc72a8d6a3d70e2bac81c21b4c0c  /mnt/data/untrimmed_fastq/54977_ID1593_8-209-Tube_S1_L001_R2_001.fastq.gz

> 6d8d188d6a1ca518915634aa8828720e  /mnt/data/untrimmed_fastq/54978_ID1593_9-220-Tube_S1_L001_R1_001.fastq.gz

> c55e0da6890bc70fdc1edca0a46da926  /mnt/data/untrimmed_fastq/54978_ID1593_9-220-Tube_S1_L001_R2_001.fastq.gz

We can compare the alphanumeric values (hashes) we received for each file between different machines to ensure file integrity. 

# fastqc - Quality control for raw sequences

```
# You can change number of cores per job by accessing fastqc.sh script.
bash fastqc.sh untrimmed_fastq /mnt/data
```

fastqc.sh script (provided for reference, no action needed)
```
#!/bin/bash

# Variables
READTYPE=$1 # either trimmed_fastq or untrimmed_fastq
DIRECTORY=$2 # either /mnt/data or ..results
# create output directory 
mkdir -p ../results/fastqc_$1

# run fastqc
# edit number of cores used with the "-t" option
fastqc -t 32 -o ../results/fastqc_$1/ $2/$1/*fastq.gz
```

## Understanding FASTQ file QC results

FastQC produces a separate report for each analyzed sample. 
When analyzing multiple samples, the number of reports to look through can become overwhelming quite fast.
To mitigate this, we will run MultiQC which aggregates the results from all FastQC reports.

```
# Create a unified report with MultiQC
multiqc ../results -o ../results
```
### Sequence Quality histograms
The y-axis on the graph shows the quality scores. The higher the score, the better the base call. The background of the graph divides the y axis into very good quality calls (green), calls of reasonable quality (orange), and calls of poor quality (red). The quality of calls on most platforms will degrade as the run progresses, so it is common to see base calls falling into the orange area towards the end of a read.

![fastqc_quality_hist](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/1e9875a1-770d-4253-b0fc-27774c93207f)

