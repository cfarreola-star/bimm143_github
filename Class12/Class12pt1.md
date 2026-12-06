---
---
# Class12: RNA Seq Analysis with DESeq2
Carlos Arreola (Tss-200322184)

\##Background

Today we will do our first RNASeq analysis of a dataset from a study of
a common synthtic glucocorticoid, called dexamethasone, on airway smooth
muscle cells.

\##Data import

There are two input CSV files to read, the first is so-called “counts”
data the 2nd is metadata about the design of the experiment (i.e. the
columns in “counts”):

``` r
counts<- read.csv("airway_scaledcounts.csv", row.names=1)
metadata<- read.csv("airway_metadata.csv")
```

``` r
length(counts$control)
```

    [1] 0

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

38694

> Q2. How many `control` cell lines do we have?

``` r
ncol(counts)
```

    [1] 8

``` r
sum(metadata$dex == "control")
```

    [1] 4

\##Analysis We want to compared “control” vs “treated” (i.e. no-drug vs
drug experiments). We can calculate the mean count value for every gean
(rows) in all 3 “control” experiments and compare it to the mean “count”
value in all “treated” experiments (i.e. columns).

1.  Extract all “control” columns
2.  Calculate the mean for each row (gene) of these columns
3.  Do the same for “treated” to get a

``` r
control.inds <- metadata$dex == "control"
```

``` r
control.counts<- counts[,control.inds]
dim(control.counts)
```

    [1] 38694     4

``` r
control.mean <- rowMeans(control.counts)
```

> Q3. How would you make the above code in either approach more robust?
> Is there a function that could help here?

If we use the original code we will be dividing by 4 coded rowSums(),
which can only be useful when its only 4 control samples, but we added
more samples or remove some samples then the result would be likely to
come out wrong. Instead of using rowSums we can use rowMeans function
where it will automatically divide the actual number of columns.

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean) For easy book-keeping lets store these two
> mean values together in one data.frame called `mycounts`

``` r
treated.mean <- rowMeans( counts[,metadata$dex == "treated"])

meancounts<- data.frame(control.mean, treated.mean)
colSums(meancounts)
```

    control.mean treated.mean 
        23005324     22196524 

> Q5 (a). Create a scatter plot showing the mean of the treated samples
> against the mean of the control samples. Your plot should look
> something like the following

``` r
plot(meancounts)
```

![](Class12pt1_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q5 (b).You could also use the ggplot2 package to make this figure
> producing the plot below. What geom\_?() function would you use for
> this plot?

We would use geom_point

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.5.2

``` r
ggplot(meancounts) + 
  aes(control.mean, treated.mean) +
  geom_point()
```

![](Class12pt1_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q6. Try plotting both axes on a log scale. What is the argument to
> plot() that allows you to do this?

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class12pt1_files/figure-commonmark/unnamed-chunk-12-1.png)

We can compare the mean values of treated and control in terms of “log
fold change values”. Typically we use log2 units of “treated/control”:

``` r
#No change = 0
log2(20/20)
```

    [1] 0

``` r
#Up x2 = 1
log2(40/20)
```

    [1] 1

``` r
# Down
log2(20/40)
```

    [1] -1

Let’s add our Log2 Fold Change `log2fc` values to our `meatcounts` data
frame.

``` r
meancounts$log2fc<- log2(meancounts$treated.mean / meancounts$control.mean)
```

``` r
head(meancounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

A. common threshold for calling a gene “up regulated” is a log2fc value
of +2. For “down regulated” it is -2.

First filter out zero count gene - as we can’t say anything about them
if we dont have any count data for them.

``` r
zero.vals <- which(meancounts[,1:2]==0, arr.ind=TRUE)

to.rm <- unique(zero.vals[,1])
mycounts <- meancounts[-to.rm,]
head(mycounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000971      5219.00      6687.50  0.35769358
    ENSG00000001036      2327.00      1785.75 -0.38194109

> Q7. What is the purpose of the arr.ind argument in the which()
> function call above? Why would we then take the first column of the
> output and need to call the unique() function?

arr.ind=True will make which()to return the row and columns positions of
the zeros rather than the flat index. Unique will be also necessary as
there can be genes with a zero value on both control and treated results
which will then appear twice on our data so unique works to remove one
copy of it

> Q. How many genes are “up regulated” at +2 or above?

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 314

> Q8. Using the up.ind vector above can you determine how many up
> regulated genes we have at the greater than 2 fc level?

``` r
up.ind <- mycounts$log2fc > 2
sum(up.ind)
```

    [1] 250

> Q9. Using the down.ind vector above can you determine how many down
> regulated genes we have at the greater than 2 fc level?

``` r
down.ind <- mycounts$log2fc < (-2)
sum(down.ind)
```

    [1] 367

> Q10. Do you trust these results? Why or why not?

It cant be trusted as there is no statistical test when looking at fold
changes, and in cases as this genes with very low count can show large
fold changes which cant be really adress if we only use a numerical
aproach

## DESeq2 Analysis

Let’s do this properly and put a P-value on these differences to keep
our inner stats nerd happy!

``` r
library(DESeq2)
```

    Warning: package 'DESeq2' was built under R version 4.5.2

    Warning: package 'S4Vectors' was built under R version 4.5.3

    Warning: package 'BiocGenerics' was built under R version 4.5.2

    Warning: package 'IRanges' was built under R version 4.5.2

    Warning: package 'GenomicRanges' was built under R version 4.5.2

    Warning: package 'Seqinfo' was built under R version 4.5.2

    Warning: package 'SummarizedExperiment' was built under R version 4.5.2

    Warning: package 'MatrixGenerics' was built under R version 4.5.2

    Warning: package 'Biobase' was built under R version 4.5.3

To use DESeq2 we neen to have our input data(our `counts` and
`metadata`) stored together in a specific format that DESeq uses.

``` r
## Setup for DESeq
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

Now we can run the main analysis with the `DESeq()` function:

``` r
dds<- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

We can get our main results table from this `dds` object with the
`results()` function:

``` r
res<- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

``` r
2000 * 0.05
```

    [1] 100

``` r
38600 * 0.05
```

    [1] 1930

## Summary Figure

A common plot in this type of work combines log2fc values and adjusted
P-values together into one figure to higlight genes to focus on that
both change allot in expression values and hthat change is significant.
Some folks calll this volcano plot.

``` r
ggplot(res) + 
  aes(log2FoldChange, padj) +
  geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12pt1_files/figure-commonmark/unnamed-chunk-27-1.png)

``` r
ggplot(res) + 
  aes(log2FoldChange, -log(padj)) +
  geom_point() +
  geom_vline(xintercept = -2, col="red") + 
  geom_vline(xintercept = 2, col="red") + 
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12pt1_files/figure-commonmark/unnamed-chunk-28-1.png)

Add color to our volcano plot to more clearly highlight the subset of
genes that we will take forward next day to further analysis…

## Save our results so far

``` r
write.csv(res, file = "my_results.csv")
```

## Adding Annotation

Our main results to date are in the object called `res`. It has only
ENSEMBLE IDs at the moment `rownames(res)`

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

We will use two bioconductor packages to add gene symbols and entrez IDs
to our result. These are **AnnotationDbi** and **org.Hs.eg.db**

To install these we need to use BiocManager `BiocManager::install()` \##
Pathway Analysis

``` r
library(AnnotationDbi)
```

    Warning: package 'AnnotationDbi' was built under R version 4.5.2

``` r
library(org.Hs.eg.db)
```

Let’s first have a peak at the different database formats we can “map”
between:

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

We can use the `mapIds()` function to translate or map our “ENSEMBL”
format rownames to gene “SYMBOL” etc.

``` r
res$symbol <- mapIds(org.Hs.eg.db,
       keys = rownames(res), # Our current IDs
       keytype = "ENSEMBL", # Their current format
       column = "SYMBOL") # The format we want!
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 7 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol
                    <numeric> <character>
    ENSG00000000003  0.163017      TSPAN6
    ENSG00000000005        NA        TNMD
    ENSG00000000419  0.175937        DPM1
    ENSG00000000457  0.961682       SCYL3
    ENSG00000000460  0.815805       FIRRM
    ENSG00000000938        NA         FGR

We can also add “GENENAME” and “ENTREZID”, can you add these in the same
way resulting in a `res$genename` and `res$entrez` columns in our main
`res` results object:

> Q11. Run the mapIds() function two more times to add the Entrez ID and
> UniProt accession and GENENAME as new columns called
> res$entrez, res$uniprot and res\$genename.

``` r
res$genename <- mapIds(org.Hs.eg.db,
       keys = rownames(res), 
       keytype = "ENSEMBL", 
       column = "GENENAME") 
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
       keys = rownames(res), 
       keytype = "ENSEMBL", 
       column = "ENTREZID")
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$uniprot <- mapIds(org.Hs.eg.db,
       keys = rownames(res), 
       keytype = "ENSEMBL", 
       column = "UNIPROT")
```

    'select()' returned 1:many mapping between keys and columns

## Pathway Analysis

For this analysis we need 3 more packages that I can isntall with
`BiocManager::install( c("pathview", "gage", "gageData"))`

``` r
library(gage)
```

    Warning: package 'gage' was built under R version 4.5.2

``` r
library(gageData)
library(pathview)
```

    Warning: package 'pathview' was built under R version 4.5.2

    ##############################################################################
    Pathview is an open source software package distributed under GNU General
    Public License version 3 (GPLv3). Details of GPLv3 is available at
    http://www.gnu.org/licenses/gpl-3.0.html. Particullary, users are required to
    formally cite the original Pathview paper (not just mention it) in publications
    or products. For details, do citation("pathview") within R.

    The pathview downloads and uses KEGG data. Non-academic uses may require a KEGG
    license agreement (details at http://www.kegg.jp/kegg/legal.html).
    ##############################################################################

As input gage wants a simple vector of importance (e.g. our log2
fold-change values) that has the correct gene IDs set as the `names()`.

``` r
x <- c(barry=1,kris=5, ana=10)
x
```

    barry  kris   ana 
        1     5    10 

``` r
names(x) <- c("student1", "student2", "student3")
x
```

    student1 student2 student3 
           1        5       10 

``` r
foldchanges <- res$log2FoldChange
names(foldchanges) <- res$entrez
```

``` r
# Load my gene-sets/pathways
data(kegg.sets.hs)
# Examine the first 2 pathways in this kegg set for humans
head(kegg.sets.hs, 2)
```

    $`hsa00232 Caffeine metabolism`
    [1] "10"   "1544" "1548" "1549" "1553" "7498" "9"   

    $`hsa00983 Drug metabolism - other enzymes`
     [1] "10"     "1066"   "10720"  "10941"  "151531" "1548"   "1549"   "1551"  
     [9] "1553"   "1576"   "1577"   "1806"   "1807"   "1890"   "221223" "2990"  
    [17] "3251"   "3614"   "3615"   "3704"   "51733"  "54490"  "54575"  "54576" 
    [25] "54577"  "54578"  "54579"  "54600"  "54657"  "54658"  "54659"  "54963" 
    [33] "574537" "64816"  "7083"   "7084"   "7172"   "7363"   "7364"   "7365"  
    [41] "7366"   "7367"   "7371"   "7372"   "7378"   "7498"   "79799"  "83549" 
    [49] "8824"   "8833"   "9"      "978"   

``` r
keggres = gage(foldchanges, gsets=kegg.sets.hs)
```

What is in our gage results?

``` r
attributes(keggres)
```

    $names
    [1] "greater" "less"    "stats"  

Look at the top 3 “down regulated” KEGG pathways

``` r
head(keggres$less, 3)
```

                                          p.geomean stat.mean        p.val
    hsa05332 Graft-versus-host disease 0.0004250607 -3.473335 0.0004250607
    hsa04940 Type I diabetes mellitus  0.0017820379 -3.002350 0.0017820379
    hsa05310 Asthma                    0.0020046180 -3.009045 0.0020046180
                                            q.val set.size         exp1
    hsa05332 Graft-versus-host disease 0.09053792       40 0.0004250607
    hsa04940 Type I diabetes mellitus  0.14232788       42 0.0017820379
    hsa05310 Asthma                    0.14232788       29 0.0020046180

We can take any of these “pathways” via their KEGG hsa ID and our
`foldchanges` vector and see how our genes map to the pathway.

``` r
pathview(gene.data=foldchanges, pathway.id="hsa05310")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/carlosarreolapedraza/Desktop/Bimm143_github/Class12

    Info: Writing image file hsa05310.pathview.png

![](hsa05310.pathview.png)

> Q12. Can you do the same procedure as above to plot the pathview
> figures for the top 2 down-reguled pathways?

``` r
pathview(gene.data=foldchanges, pathway.id="hsa05332")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/carlosarreolapedraza/Desktop/Bimm143_github/Class12

    Info: Writing image file hsa05332.pathview.png

``` r
pathview(gene.data=foldchanges, pathway.id="hsa04940")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/carlosarreolapedraza/Desktop/Bimm143_github/Class12

    Info: Writing image file hsa04940.pathview.png

![](hsa05332.pathview.png)

![](hsa04940.pathview.png)
