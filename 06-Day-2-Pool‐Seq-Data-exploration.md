# Calculate summary statistics with grenedalf

> **Objectives**
> * Learn about software for calculating summary statistics from pooled sequences.
> * Calculate summary statistics with grenedalf
> * Learn to simulate Pool-Seq data sets
> 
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
This step is not necessary as grenedalf can work with BAM files.
However converting to sync file provides a computation speed advantage.

Navigate to the "acorn_poolseq_pipeline" folder.
You can check what is your current folder (directory) by typing:
```bash
pwd
```

Use the command `cd` to reach "acorn_poolseq_pipeline" if necessary.

Now let's run our conversion script

```bash
bash grenedalf_sync.sh
```

grenedalf_sync.sh script (for reference - DO NOT RUN)
```bash
#!/bin/bash

mkdir -p ../results/frequencies

# declare variables
BAM=../results_bak/align_bak/
OUTPUT=../results/frequencies

grenedalf sync \
    --sam-path $BAM/*Q20.markdup.bam \
    --out-dir $OUTPUT \
    --file-prefix bamfiles_ \
    --compress \
    --log-file $OUTPUT/grenedalf_sync_log.txt \
    --allow-file-overwriting \
    --threads 4
```

## Calculate F<sub>ST</sub> in windowed mode
```bash
bash grenedalf_fst.sh
```

grenedalf_fst.sh script (for reference - DO NOT RUN)
```bash
#!/bin/bash

mkdir -p ../results/frequencies

# declare variables
OUTPUT=../results/frequencies
SYNC=../results/frequencies/bamfiles_sync.gz
POOLSIZES=/mnt/data/pool_sizes

grenedalf fst \
    --window-type sliding \
    --window-sliding-width 1000 \
    --method unbiased-nei \
    --pool-sizes $POOLSIZES \
    --filter-sample-min-count 8 \
    --filter-sample-max-coverage 500 \
    --filter-sample-min-coverage 50 \
    --filter-total-only-biallelic-snps \
    --sync-path $SYNC \
    --out-dir $OUTPUT \
    --log-file $OUTPUT/grenedalf_fst_log.txt \
    --allow-file-overwriting \
    --threads 4
```

Have a look at the output file which should be called 'fst.csv'  

## Calculate diversity statistics

## Simulate Pool-Seq data
```bash
bash grenedalf_sim.sh
```

grenedalf_sim.sh script (for reference - DO NOT RUN)
```bash
#!/bin/bash

OUTPUT=../results/frequencies

grenedalf simulate \
    --format sync \
    --random-seed 46 \
    --coverages 50,50,50,50 \
    --mutation-count 1000 \
    --length 50000 \
    --out-dir $OUTPUT \
    --compress \
```
## Calculate pairwise whole genome F<sub>ST</sub>

```bash
bash grenedalf_fst.genome.sh
```

We also need to create a file for pool sizes
```bash
cd ../results/frequencies
```

```bash
touch pool_sizes
```

```bash
nano pool_sizes
```

We will declare that all four of our simulated populations have a pool size of 20.
Therefore our file should look like this:
>20  
>20  
>20  
>20  

Save the file by typing:  
Control + X and then Y


grenedalf_fst_genome.sh (for reference - DO NOT RUN)
```bash
#!/bin/bash

mkdir -p ../results/frequencies

# declare variables
OUTPUT=../results/frequencies
SYNC=../results/frequencies/simulate.sync.gz
POOLSIZES=pool_sizes_sim

grenedalf fst \
    --window-type genome \
    --method unbiased-nei \
    --pool-sizes $OUTPUT/$POOLSIZES \
    --filter-sample-min-count 8 \
    --filter-sample-max-coverage 500 \
    --filter-sample-min-coverage 8 \
    --filter-total-only-biallelic-snps \
    --sync-path $SYNC \
    --out-dir $OUTPUT \
    --log-file $OUTPUT/grenedalf_fst_log.txt \
    --allow-file-overwriting \
    --threads 4
```


# Plan
1. BAM to sync
2. windowed fst for two pools
3. windowed diversity stats?
4. simulate data
5. pairwise whole genome fst for simulated pools

cd ../results/frequencies

touch pool_sizes

nano pool_sizes

#input:
20
20
20
20

#save file