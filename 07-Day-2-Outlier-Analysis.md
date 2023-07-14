# Detecting outliers with PCAdapt

This analysis will be carried out in R.

We will create an RMarkdown document, which allows us to create a script in a way that is easily readable by both computers and humans. Furthermore, except of the normal outputs of the script we also a receive a report with figures right next to the code used to produce them. This is similar to how Jupyter notebooks for python and other languages work.  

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