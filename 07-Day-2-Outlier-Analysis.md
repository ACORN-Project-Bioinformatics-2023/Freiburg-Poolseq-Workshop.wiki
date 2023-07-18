# Detecting outliers with PCAdapt

**Objectives**
> Learn how to use PCAdapt to detect outlier SNPs
>

This analysis will be carried out in R.

We will create an RMarkdown document, which allows us to create a script in a way that is easily readable by both computers and humans. Furthermore, except of the normal outputs of the script we also a receive a report with figures right next to the code used to produce them. This is similar to how Jupyter notebooks for python and other languages work.  

Let's run the script and we are goint to discuss it later

```bash
cd
```

```
cd ngs_training/acorn_poolseq_pipeline
```

```bash
Rscript -e "rmarkdown::render('outlier_detection.Rmd')"
```

Once we are done we can download the report by typing:
```bash
scp <username>@141.244.67.203:~/ngs_training/acorn_poolseq_pipelin/outlier_detection.html .
```

Now let's discuss our script while it is running!
At the start of each RMarkdown document we add metadata
```r
---
title: "ACORN Pool-Seq PCAdapt outlier SNPs"
author: "Nikolaos Tourvas"
date: "`r format(Sys.time(), '%Y-%m-%d')`"
output: 
  html_document:
    code_download: yes
    code_folding: show
    theme: default
    toc: yes
    toc_float: yes
    keep_md: no
---
```
```r
r setup, include=FALSE
knitr::opts_chunk$set(echo = TRUE)
```

# Setup

## Palettes
We will also add a couple of color palettes for graphics

[Wong](https://www.nature.com/articles/nmeth.1618) palette is colorblind friendly 
```r
cb_paired=c("#B1DF8A","#33A02C","#A6CEE3","#1F78B4","#FB9A99","#E31A1C",
            "#CAB2D6","#6A3D9A","#FDBF6F","#FF7F00","grey50","#B15928",
            "black")

wong=c("#000000","#E69F00","#56B4E9","#009E73","#CC79A7","#F0E442","#006699",
         "#D55E00")
```

## Libraries
Here we load the R libraries we will need
```r
library(poolfstat)
library(pcadapt)
library(qvalue)
library(ggplot2)
library(dplyr)
library(stringr)
```

create a directory to output graphics
```bash
mkdir -p ../results/figs
```

## Load data
> _Note: PCAdapt supports importing bed files. However bed files 
> are NOT appropriate for Pool-Seq data as software such as plink 
> treat pools as individuals_
```r
pool209220 <- vcf2pooldata(vcf.file = "/mnt/results/VCF/Qrob_total_filter2.snp.vcf",
                           poolnames = c("209", "220"),
                           poolsizes = c(44, 47))
```

Verify chromosomes were loaded correctly
```r
unique(pool209220@snp.info$Chromosome)
```

Filter for coverage (not necessary)
```r
filtered <- vcf2pooldata(vcf.file ="/mnt/results/VCF/Qrob_total_filter2.snp.vcf",
                         poolnames = c("209", "220"),
                         poolsizes = c(44, 47),
                         min.cov.per.pool = 45,
                         max.cov.per.pool = 450,
                         min.maf = 0.05)
```

Extract allele frequencies
```r
ref_freq <- t(filtered@refallele.readcount / filtered@readcoverage)
```

# Analysis
Keep only SNPs found in Chromosomes, NOT scaffolds!
```r
#get chromosome info
chrom <- filtered@snp.info
str(chrom)
dim(chrom)

# find rows of chromosome SNPs
chrom <- dplyr::filter(chrom, str_detect(Chromosome, "Qrob_Chr"))
# filter pcadapt input file
pcadapt_pre_input <- ref_freq[ ,1:nrow(chrom)]
```

```r
pcadapt_input <- read.pcadapt(pcadapt_pre_input, type = "pool")
```

## Initialize PCAdapt  
PCAdapt offers a SNP thinning function, but it is not available for pooled
data as it is impossible to calculate LD
```r
res <- pcadapt(pcadapt_input, K=1, min.maf = 0.05)
#The same as res <- pcadapt(pcadapt_input,K=2)
summary(res)
```

>_Hint: PCAdapt sets by default a minimum allele frequency (MAF) filter of 5%. Users can edit this filter as they deem necessary. After running the analysis, PCAdapt will produce P-values for each SNP, but will skip SNPs below MAF. Therefore the final list of P-values will contain NAs for rejected SNPs_

To evaluate if LD might be an issue for our dataset, we will display the loadings (contributions of each SNP to the PC) and  evaluate if the loadings are clustered in a single or several genomic regions.
```r fig.width=10, fig.height=10
par(mfrow = c(2, 2))
for (i in 1:1)
  plot(res$loadings[, i], pch = 19, cex = .3, 
       col = rgb(red=0, green=0, blue=1, alpha = 0.2),
       ylab = paste0("Loadings PC", i))
```
![Alt text](image.png)

We want to avoid PC loadings as found below:  
![Alt text](image-1.png)

> _Discussion point: Our data set looks quite clean in terms of LD, even though we did not remove any SNPs. Why could that be?_
>

## Make a PCA plot
```r
plot(res, option = "scores", pop = c("209", "220"))
```

> Because we are working with only two pools, PCAdapt produces only one principal component. Therefore, we do not get a valid PCA plot.

## Decide how many PCA axes (K) to use
Investigate screeplot  
From PCAdapt help: The ‘scree plot’ displays in decreasing order the percentage of variance explained by each PC. Up to a constant, it corresponds to the eigenvalues in decreasing order. The ideal pattern in a scree plot is a steep curve followed by a bend and a straight line. The eigenvalues that correspond to random variation lie on a straight line whereas the ones that correspond to population structure lie on a steep curve. We recommend to keep PCs that correspond to eigenvalues to the left of the straight line (Cattell’s rule).
>_Hint: You can also decide based on PCA plots for axes 3,4 or more_
```r
plot(res,option="screeplot")
```

Rerun pcadapt with the chosen number of PCA axes
```r
# res <- pcadapt(pcadapt_input, K=1, min.maf = 0.05)
# #The same as res <- pcadapt(pcadapt_input,K=2)
# summary(res)
```

list of outliers
```r
padj <- p.adjust(res$pvalues, method = "fdr")
alpha <- 0.01
outliers <- which(padj < alpha)
length(outliers)
```

```r
plot(res, option = "qqplot")
```
From PCAdapt help: This plot confirms that most of the p-values follow the expected uniform distribution. However, the smallest p-values are smaller than expected confirming the presence of outliers.
![image](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/570ebfb8-e4d5-49c2-a7a2-8114c5a6689c)

```r
hist(res$pvalues, xlab = "p-values", main = NULL, breaks = 50, col = "orange")
```
From PCAdapt help: A histogram of p-values confirms that most of the p-values follow an uniform distribution. The excess of small p-values indicates the presence of outliers.
![image](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/77949ea7-22a9-4603-9fa9-27c80ada58e3)



```r
plot(res, option = "stat.distribution")
```
From PCAdapt help: The presence of outliers is also visible when plotting a histogram of the test statistic Dj (Mahalanobis distance)
![image](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/d3317c77-461a-4a06-9f69-0c838f0c2bc0)



Export outlier SNPs as a text file
```r
write.csv(x = outliers,
          file = "../results/VCF/pcadapt_outliers.csv",
          quote = FALSE, row.names = FALSE, col.names = FALSE)
```

Make Manhattan plot by chromosome
NA p values arise because of MAF filter
MAF filter works differently in poolfstat and pcadapt
In poolfstat MAF filter is global (as if the data consisted of one pop only)
PCAdapt MAF filter is applied per population (pool) basis
```r fig.width=10, fig.height= 5
# ggplot2 code to produce plot
pca_df <- as.data.frame(cbind(chrom, padj))
colnames(pca_df) <- c("chr", "position", "ref", "alt", "pvalues")
pca_df$chr <- gsub(pattern = "Qrob_Chr0", replacement = "", pca_df$chr)
pca_df$chr <- gsub(pattern = "Qrob_Chr", replacement = "", pca_df$chr)
pca_df$chr <- as.factor(reorder(pca_df$chr, sort(as.integer(pca_df$chr))))
str(pca_df)

manh_p <- ggplot(data = pca_df, 
                 aes(x = position, 
                     y = -log10(pvalues),
                     color = reorder(chr,sort(as.numeric(chr))))) +
  facet_wrap(~chr, scales = "free_x", nrow=1, strip.position = "bottom") +
  geom_point(alpha = 1, size = 0.8) +
  geom_abline(intercept = -log10(sort(padj)[length(outliers)]), 
              slope = 0, linetype = "dashed") +
  scale_color_manual(values = rep(wong[-6], 3)) +
  theme_minimal() +
  theme(legend.position = "none",
        axis.text.x=element_blank(),
        axis.ticks.x=element_blank(),
        panel.spacing = unit(0, "lines")) +
  xlab("Chromosome") + ylab("-log10(p-value)")

manh_p + 
    theme(panel.grid.major.x = element_line(colour = NA,
      linetype = "blank"),
      panel.grid.minor = element_line(linetype = "blank"),
      plot.background = element_rect(fill = "white", color = "white"))

# save plot
ggsave(filename = "Qrob_pcadapt-p-values-by-chr.pdf",
       path = "../results/figs", dpi=300,
       width = 10, height = 5)
```
![image](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/1a2d941b-cdb0-40bb-9136-571d360a03b8)


```r fig.width=10, fig.height=24
# ggplot2 code to produce plot
manh_p2 <- ggplot(data = pca_df, 
                  aes(x = position / 10^6, 
                      y = -log10(pvalues),
                      color = chr)) +
  facet_wrap(~chr, scales = "free", ncol=1, strip.position = "top") +
  geom_point(alpha = 1, size = 0.8) +
  geom_abline(intercept = -log10(sort(padj)[length(outliers)]), 
              slope = 0, linetype = "dashed") +
  scale_color_manual(values = rep(wong[-6], 4)) +
  theme_bw() +
  theme(legend.position = "none",
        panel.grid.major.x = element_line(colour = NA, linetype = "blank"),
        panel.grid.minor = element_line(linetype = "blank"),
        panel.spacing = unit(0, "lines")) +
  xlab("Position (Mb)") + ylab("-log10(p-value)") +
  scale_x_continuous(labels = scales::comma)

manh_p2 + 
    theme(plot.background = element_rect(fill = "white", color = "white"))

# save plot
ggsave(filename = "Qrob_pcadapt-p-values-by-chr2.pdf",
       path = "../results/figs", dpi=300,
       width = 10, height = 24)
```

![image](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/bcf4373b-833f-42a6-8026-7dd667308178)

# Filter out adaptive SNPs
We can filter out the putatively under selection SNPs from our
dataset and revisit population diversity and differntiation statistics or make a Maximum Likelihood dendrogram with [TREEMIX]().

Unfortunately, code not provided at the moment :)  


![image](https://upload.wikimedia.org/wikipedia/commons/5/5f/Under-construction5.gif)