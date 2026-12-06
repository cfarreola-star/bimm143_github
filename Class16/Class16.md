---
---
# Class16 Analyzing sequencing data in the cloud
Carlos Arreola(Tss:200322184)

## A mini example: from a given paper to raw reads

> **Q.** What shell command can you use to view the top few files of
> your FASTQ file?

Use head SRR600956.fastq to view the top few files of the FASRQ file

> **Q.** What length are these sequence reads?

The reads are 38bp

> **Q.** Can you use the grep command to determine how many total reads
> are in this file?

There are around 25,849,655 reads

> **Q.** Does you number of reads from grep match the name of the last
> read in the file? If not why not?

The last read does match as it reads 25849655

## Working with RNA-Seq data

> **Q.** How would you check that these files with extension ‘.fastq’
> actually look like what we expect for a FASTQ file? You could try
> printing the first few lines to the shell standard output:

head SRR2156848_1.fastq

> **Q.** How could you check the number of sequences in each file?

grep -c “@SRR” SRR2156848_1.fastq 2959900

> **Q.** Check your answer with the bottom of the file using the tail
> command and also check the matching mate pair FASTQ file. Do these
> numbers match? If so why or why not?

The number does match using the tail command for each of the FASTQ file

> **Q.** Download the other 3 datasets (SRR2156849, SRR2156850 and
> SRR2156851) we need for our analysis, first with prefetch and then
> process with fasterq-dump

prefetch SRR2156849 SRR2156850 SRR2156851 fasterq-dump SRR2156849
SRR2156850 SRR2156851

> **Q.** Check you have pairs of FASTQ files for all four datasets and
> that they have the same number of counts in each pair?

`ls *.fastq` `grep -c "@SRR" *.fastq` Each of the \_1 and \_2 pairs will
have the same number of reads

## Transcript quantification via pseudoalignment

> **Q.** Can you run kallisto to print out its citation information?

Code to print out citation information `kallisto cite`

Bray, N., Pimentel, H., Melsted, P. et al. Near-optimal probabilistic
RNA-seq quantification. Nat Biotechnol 34, 525–527 (2016)

## Quantifying transcripts

> **Q.** Now run the quantification calculation for the remaining
> samples:

kallisto quant -i hg19.ensembl -o SRR2156849_quant SRR2156849_1.fastq
SRR2156849_2.fastq

kallisto quant -i hg19.ensembl -o SRR2156850_quant SRR2156850_1.fastq
SRR2156850_2.fastq

kallisto quant -i hg19.ensembl -o SRR2156851_quant SRR2156851_1.fastq
SRR2156851_2.fastq

## Check your results

> **Q.** Have a look at the TSV format versions of these files to
> understand their structure. What do you notice about these files
> contents?

There are four files that are listed on the same transcript, although
their counts and TPM values differ from each other. Additionally some of
the values are zero where other have values above zero.

## Downstream analysis

``` r
# BiocManager::install("tximport")
library(tximport)
```

    Warning: package 'tximport' was built under R version 4.5.2

``` r
# setup the folder and file-names to read
folders <- dir(pattern="SRR21568*")
samples <- sub("_quant", "", folders)
files <- file.path( folders, "abundance.h5" )
names(files) <- samples

txi.kallisto <- tximport(files, type = "kallisto", txOut = TRUE)
```

    1 2 3 4 

``` r
head(txi.kallisto$counts)
```

                    SRR2156848 SRR2156849 SRR2156850 SRR2156851
    ENST00000539570          0          0    0.00000          0
    ENST00000576455          0          0    2.62037          0
    ENST00000510508          0          0    0.00000          0
    ENST00000474471          0          1    1.00000          0
    ENST00000381700          0          0    0.00000          0
    ENST00000445946          0          0    0.00000          0

``` r
colSums(txi.kallisto$counts)
```

    SRR2156848 SRR2156849 SRR2156850 SRR2156851 
       2563611    2600800    2372309    2111474 

``` r
sum(rowSums(txi.kallisto$counts)>0)
```

    [1] 94561

``` r
to.keep <- rowSums(txi.kallisto$counts) > 0
kset.nonzero <- txi.kallisto$counts[to.keep,]
```

``` r
keep2 <- apply(kset.nonzero,1,sd)>0
x <- kset.nonzero[keep2,]
```

## Principal Component Analysis

``` r
pca <- prcomp(t(x), scale=TRUE)
```

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3   PC4
    Standard deviation     183.6379 177.3605 171.3020 1e+00
    Proportion of Variance   0.3568   0.3328   0.3104 1e-05
    Cumulative Proportion    0.3568   0.6895   1.0000 1e+00

``` r
plot(pca$x[,1], pca$x[,2],
     col=c("blue","blue","red","red"),
     xlab="PC1", ylab="PC2", pch=16)
```

![](Class16_files/figure-commonmark/unnamed-chunk-9-1.png)

> **Q.** Use ggplot to make a similar figure of PC1 vs PC2 and a
> separate figure PC1 vs PC3 and PC2 vs PC3.

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.5.2

``` r
library(ggrepel)

mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC1, PC2, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class16_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
library(ggplot2)
library(ggrepel)

mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC1, PC3, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class16_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
library(ggplot2)
library(ggrepel)

mycols <- c("blue","blue","red","red")

ggplot(pca$x) +
  aes(PC2, PC3, label=rownames(pca$x)) +
  geom_point( col=mycols ) +
  geom_text_repel( col=mycols ) +
  theme_bw()
```

![](Class16_files/figure-commonmark/unnamed-chunk-12-1.png)
