> **Objectives**
> * Introduce a method for validating allele frequencies derived from pooled sequencing data
> * Becoming more familiar with the structure of VCF files
> * Extract useful information from VCF files
> * Gain deeper insights on writing reproducible scripts

# The problem at hand

For several downstream analyses we are interested in allele frequencies at chosen loci. Allele frequencies are typically determined by simply calculating the proportion of individuals that carry an allele. In datasets that call genotypes per individual, this calculation is trivial. However, pool-sequencing data lacks individually called genotypes. The allele frequency is instead approximated by the number of reads for each allele, divided by the total number of reads mapped to a locus. 

Individuals belonging to a population may not contribute _perfectly_ equal numbers of high-quality reads at a given locus. The number of reads that are mapped by individual is somewhat stochastic due to the nature of shotgun resequencing. It is therefore important to validate the approximation of allele frequencies in pool-sequencing experiments. Several studies have reported that this approximation is generally valid. Of course, best practice dictates we check for ourselves whether it is true for our data. We do this simply by performing a linear regression between the allele frequencies found using individual sequencing and pool sequencing. 
