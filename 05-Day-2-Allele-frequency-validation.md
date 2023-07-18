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

Any line in a VCF that is preceded by a `#` is part of the header. What we've seen so far is a whole bunch of lines with a double hash `##`. Lines with the double hash describe the overall contents of the file. In the output so far we can spot that there is information about the VCF version, some filters that have been applied, and then a whole lot of `INFO` and `FORMAT` lines. We will get to them shortly. First, scroll down through the VCF header using the arrow keys for just a little. At some point, you will start seeing a whole lot of lines starting with `##contig=<ID=`. This is a list of all the contigs that are present in the VCF, which lets other programmes know where to look for specific sites or regions. 

We could keep scrolling. Let's make it easy on ourselves though, and skip to the last bit of the header. Use the following command:

```bash
bcftools view Aquarel_Example_Poolsequencing.vcf.gz | grep '#' | tail
```

The output here is quite interesting. First, we see another couple of lines with double hashes. Some of it is the tail end of the contig list. Then there are a few lines that sum up how the VCF has been edited in the past. In this case, it has gone through bcftools a couple of times for modifications.

The most interesting line is the last one. It starts out with just a single hash `#`. **This is the header of the actual table that is stored in the VCF.** It starts out quite standard with some information about where our variant is situated within the genome (`CHROM`, `POS`) and an (optional) identification tag for the variant site(`ID`). Then it gives us the base that is found in the reference genome, and the alternate allele (`REF`, `ALT`). Then it gives information about the quality of the mapping at this particular site and what filters the site did and did not pass (`QUAL`, `FILTER`). Note that filtering often doesn't actually remove a variant from a VCF, but simply marks it with whether the site passed or failed the filter. For now, this is nothing to worry about. This file is clean.

So far, we are just looking at a regular table (BORING!!!) and we are ready for some action. The `INFO` and `FORMAT` fields are where the magic happens. The `INFO` field can contain all sorts of metrics that are specific to a _site_. The possible metrics were all described at the start of the VCF header behind the double hashes. The metrics that are displayed in this field can be different depending on what data you are storing in your VCF, and what programmes you used to create and process it.

The `FORMAT` column is the funkiest of all. It describes how the reader (or the computer) should interpret all the remaining columns. A simple example of a `FORMAT` column entry would be `GT:GQ:SDP:DP`. If we look back at the top of our VCF header, we can find that this means the following:

> ##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">

> ##FORMAT=<ID=GQ,Number=1,Type=Integer,Description="Genotype Quality">

> ##FORMAT=<ID=SDP,Number=1,Type=Integer,Description="Raw Read Depth as reported by SAMtools">

> ##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Quality Read Depth of bases with Phred score >= 20">


The `FORMAT` column itself does not contain any information about the sites, or the samples. Its only function is to instruct the 'reader' where to find information within other columns. The remaining columns of the VCF will all be read in the order specified by `FORMAT`, with `:` as a separator between consecutive pieces of information. These remainining columns each represent one individual or pool.

Small extra note: The `GT` part of a formated column has a slightly funny syntax. A zero indicates reference, a 1 indicates alternate allele. It is written as 0/0 (Homozygote reference), or 0/1 (heterozygote), or 1/1 (Homozygote alternate). If our data is phased (we know what chromosome each of the alleles is on), then the `/` becomes a `|`, for instance 0|1. 

To be extra clear:

* **The VCF header** shows the 'reader' what information is present in the file for each of the sites (double hashes `##`) **AND** shows the 'reader' what information each of the columns contains (single hashes `#`).
* **The rows of the VCF** represent one _site_ or _variant_ each.
* **The columns of the VCF** 1) contain general information for this site that applies across all samples (all columns up to `FORMAT`) and 2) contain information about what each of the samples look like at this site (all columns after `FORMAT`).

Don't worry if this is not immediately intuitive. It will come with time (took me about a year of working with vcfs). What's important to remember for now is that you can look up what information in your VCF is present for each of your samples by studying the header (especially the first 30 or so lines).

Before we move on to a script that takes data from VCFs, let's quickly look at a part of the VCF that actually contains data. The following one-liner is incredibly useful for this. I personally use it all. the. time. when performing small sanity checks on my data.
```bash
bcftools view Aquarel_Example_Poolsequencing.vcf.gz | grep -v '#' | less # By using '-v', grep only passes on lines that are NOT part of the VCF header.
```
As handy as this one liner is (and it is handy), this output is quite messy. It would be much easier if we can quickly look at this same output, but for just one site, and one individual. Here you go:

```bash
bcftools view -s Sample4 Aquarel_Example_Poolsequencing.vcf.gz | grep -v '#' | head -n 1 # the bcftools flag '-s' allows us to isolate just 1 individual. 'head -n 1' prints only the first line of the output, which represents one site.
```

Take some time to study this and see if you recognize some of the elements that we discussed.

# Extracting useful information from VCFs

## Example: Pool data

Besides `view`, bcftools has a whole boatload of other useful functions. `view` is ideal for browsing through a VCF file. The `query` function is there to effectively extract the infomation that we identified as useful.

To extract columns using `bcftools query`, we can use the flag `-f`. You specify which columns you are interested in using the following syntax:
```bash
#Extract the chromosome, position, reference allele and alternate allele and place them in a text file. The result will be a space-delimited table. 
#Notice that we use '%' to call on each of the fields, and that the entire query is in quotations. 
#The '\n' makes sure that information of each site is printed on a new line.
bcftools query -f '%CHROM %POS %REF %ALT \n' Aquarel_Example_Poolsequencing.vcf.gz > Example_Table.txt 
```

So far, we are only extracting information from the 'simple' columns that apply across samples. What if we want to get information that is specific to samples as well as sites? Remember that the columns for each individual contain a lot of information in a format specified by the `FORMAT` column. To retrieve the sample-specific information we are after, use straight brackets `[]`. 

```bash
#We are only taking information from one sample '-s Sample4' for the sake of simplicity.
#We also extract read depth, the number of variant-supporting bases, and the allele frequency estimated for this sample (pool) at this specific site.
bcftools query -s Sample4 -f '%CHROM %POS %REF %ALT [%DP %AD %FREQ]\n' Aquarel_Example_Poolsequencing.vcf.gz > Example_Table_2_Electric_Boogaloo.txt 
```

Nice! we now have a simplified table that contains all the information about allele frequency that we need. 

### bcftools

bcftools, in combination with bedtools and vcftools, is about the most useful and versatile tool out there. This tutorial really just covers the tip of the iceberg. So far all we looked at is viewing and extracting. bcftools also allows you to filter, transform, reformat, annotate, merge, check, sort... the list goes on. Whenever you want to modify a vcf, the bcftools manual page is always your first stop to find out how. 

## Individual data and VCF limitations

So far, all of our examples concerned pool sequencing data. How does it work when we want to extract information from individual sequencing data? In most cases, the answer is 'in pretty much the same way'. 

In most cases.

![](https://i1.sndcdn.com/artworks-WI3XFRhLyK3nRZmF-3hPK3A-t500x500.jpg)

VCFs are flexible, but not infinitely so. Whenever you are after information that is based on multiple samples (which, traditionally, allele frequency _is_), you will need to use a tool. Lucky for us, allele frequencies are commonly needed and there's a nice, simple tool for it. 

# Reviewing a script

We are now going to run through a script that takes information from a VCF file in two ways: 1) by extracting it directly from a vcf and then processes it further in a simple table format and 2) by running a tool and processing its output. The script is available on the ACORN github homepage. Make sure that you are in the directory in which you placed the example VCFs and retrieve the file **_AlleleFreqRegression_MainScript.sh_** as well as the supporting R-script **_AlleleFreqRegression_MainScript.R_** from the repository. Make sure that they are in the same directory.

```bash
cd
```

```bash
cd ngs_training/acorn_poolseq_pipeline
```

```bash
git pull
```

Go ahead and open the bash script using less. Take some time to read through the script. For now, we can simply discuss it.

```bash
less AlleleFreqRegression_MainScript.sh
```



