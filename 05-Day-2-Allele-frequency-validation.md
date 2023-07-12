> **Objectives**
> * Introduce a method for validating allele frequencies derived from pooled sequencing data
> * Becoming more familiar with the structure of VCF files
> * Extract useful information from VCF files
> * Gain deeper insights on writing reproducible scripts

# The problem at hand

For several downstream analyses we are interested in the allele frequencies at certain loci. In datasets that call genotypes per individual, calculating this metric is trivial. We know exactly how many individuals carry an allele and whether they are homozygous or heterzygous. However, pool-sequencing data lacks individually called genotypes. The allele frequency is instead approximated by taking the number of reads for each allele, and dividing it by the total number of reads mapped to a locus. In technical terms, we are calculating the proportion of each allele's contribution to the total readdepth. 

Individuals belonging to a population may not contribute _perfectly_ equal numbers of high-quality reads at a given locus. The number of reads that are mapped per individual is somewhat stochastic due to the nature of shotgun resequencing. It is therefore important to validate the approximation of allele frequencies in pool-sequencing experiments. Several studies have reported that this approximation is generally valid. Of course, we still check for ourselves whether it is true for our data. We do this simply by performing a linear regression between the allele frequencies found using individual sequencing and pool sequencing. 

## Example; Aquarel data

The data we will use comes from the Aquarel project. We will be using two VCFs:
* **A pool sequencing VCF** (PoolSeq) which contains the genotypes for all pools that were used in the aquarel project.
* **An individual sequencing VCF** (IndSeq) which contains the genotypes of twenty individuals. DNA from these twenty individuals was also used to construct one of the pools that is present in the PoolSeq vcf.

Hard filters have been applied to both VCFs. Masking is not of great concern for this dataset, as it is constructed from exome sequences only (remember from yesterday that masks are there to help us deal with inherently messy regions in whole genomes). 

We have already been working with VCFs, but we were never truly forced to understand them. We just tell a program to filter them for us. Pretty 'hands off' Unfortunately, there are no 'off-the-shelf' tools that will simply take these two inputs and spit out an answer. We will actually have to take a look under the hood of our VCFs to see what data we can make use of. We will look at how to inspect VCFs and try to understand how data is stored in the two VCFs that we are working with. We will then have a look at how you can extract useful information and process it using a script I wrote. This will give us an opportunity to practice how to read a script and review some more tips.

# The VCF file

VCF files are very flexible. The same format can be used for SNPs, both biallelic and multi-allelic ones, and for insertions, deletions, transposable elements etc etc etc. You can also store invariant sites in them (if you have a thing for 100+ GB files you'll love this functionality). How does a VCF pull of this flexibility? Simply put, a VCF file is a table with a built-in manual for the 'reader' (reader in quotation marks here, since most times the computer does the reading for us).

We can have a look at this 'manual'. It's located at the very top of the VCF file. We call this 'manual' the header. The best tool to inspect a VCF is the `view` function of `bcftools`. This will let you inspect the file regardless of whether it is gzipped or not. This is extremely useful because constantly zipping and unzipping VCF files between inspections costs a lot of disk space and computation. Now, before you type in `bcftools view Aquarel_Example_Poolsequencing.vcf.gz`, consider that VCF files are huge. Make sure you pipe it to `less` or `head` to avoid filling your terminal with junk.

```bash
bcftools view Aquarel_Example_Poolsequencing.vcf.gz | less
```
> ##fileformat=VCFv4.1

> ##FILTER=<ID=PASS,Description="All filters passed">

> ##source=VarScan2

> ##INFO=<ID=ADP,Number=1,Type=Integer,Description="Average per-sample depth of bases with Phred score >= 20">

> ##INFO=<ID=WT,Number=1,Type=Integer,Description="Number of samples called reference (wild-type)">

> ##INFO=<ID=HET,Number=1,Type=Integer,Description="Number of samples called heterozygous-variant">

> ##INFO=<ID=HOM,Number=1,Type=Integer,Description="Number of samples called homozygous-variant">

> ##INFO=<ID=NC,Number=1,Type=Integer,Description="Number of samples not called">

> ##FILTER=<ID=str10,Description="Less than 10% or more than 90% of variant supporting reads on one strand">

> ##FILTER=<ID=indelError,Description="Likely artifact due to indel reads at this position">

> ##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">

> ##FORMAT=<ID=GQ,Number=1,Type=Integer,Description="Genotype Quality">

> ##FORMAT=<ID=SDP,Number=1,Type=Integer,Description="Raw Read Depth as reported by SAMtools">

> ##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Quality Read Depth of bases with Phred score >= 20">

> ##FORMAT=<ID=RD,Number=1,Type=Integer,Description="Depth of reference-supporting bases (reads1)">

> ##FORMAT=<ID=AD,Number=1,Type=Integer,Description="Depth of variant-supporting bases (reads2)">

> ##FORMAT=<ID=FREQ,Number=1,Type=String,Description="Variant allele frequency">

> ##FORMAT=<ID=PVAL,Number=1,Type=String,Description="P-value from Fisher's Exact Test">

> ##FORMAT=<ID=RBQ,Number=1,Type=Integer,Description="Average quality of reference-supporting bases (qual1)"

Okay don't worry, I won't be pasting output in _all_ the time.
