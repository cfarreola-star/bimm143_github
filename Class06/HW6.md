---
---
# Homework 6: R Functions
Carlos Arreola (TSS-200322184)

\#Section 1: Improving analysis code by writing functions \>(A.) Can you
improve this analysis code?

``` r
df <- data.frame(a=1:10, b=seq(200,400,length=10),c=11:20,d=NA)
df$a <- (df$a - min(df$a)) / (max(df$a) - min(df$a))
df$b <- (df$b - min(df$a)) / (max(df$b) - min(df$b))
df$c <- (df$c - min(df$c)) / (max(df$c) - min(df$c))
df$d <- (df$d - min(df$d)) / (max(df$a) - min(df$d))
```

> (B.) Next improve the below example code for the analysis of protein
> drug interactions by abstracting the main activities in your own new
> function.

# Can you improve this analysis code?

``` r
library(bio3d) 
s1 <- read.pdb("4AKE")  # kinase with drug
```

      Note: Accessing on-line PDB file

``` r
s2 <- read.pdb("1AKE")  # kinase no drug 
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
s3<- read.pdb("1E4Y")  # kinase with drug 
```

      Note: Accessing on-line PDB file

``` r
s1.chainA <- trim.pdb(s1, chain="A", elety="CA") 
s2.chainA <- trim.pdb(s2, chain="A", elety="CA") 
s3.chainA <- trim.pdb(s1, chain="A", elety="CA") 
s1.b <- s1.chainA$atom$b 
s2.b <- s2.chainA$atom$b
s3.b <- s3.chainA$atom$b 
plotb3(s1.b, sse=s1.chainA, typ="l", ylab="Bfactor")
```

![](HW6_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
plotb3(s2.b, sse=s2.chainA, typ="l", ylab="Bfactor")
```

![](HW6_files/figure-commonmark/unnamed-chunk-2-2.png)

``` r
plotb3(s3.b, sse=s3.chainA, typ="l", ylab="Bfactor") 
```

![](HW6_files/figure-commonmark/unnamed-chunk-2-3.png)

> **Q1**. What type of object is returned from the read.pdb() function?

The read.pdb() object will give you a list of data which includes
“atoms”, numeric matrix “xyz”, beta “sheet” information, “seqres”
(aminoacids), “calpha” (C-alpha atoms), “remark” records, and “call”
matched function.

``` r
library(bio3d) 
s1 <- read.pdb("4AKE")  # kinase with drug
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmprEO4Lr/4AKE.pdb exists.
    Skipping download

> **Q2**. What does the trim.pdb() function do?

Create new smaller protein structures called PDB which are filter from
larger protein that have subset of atoms, chains and residues

> **Q3**. What input parameter would turn off the marginal black and
> grey rectangles in the plots and what do they represent in this case?

The specific parameter would be the “sse” on the “plotb3(s1.b,
sse=s1.chainA, typ=”l”, ylab=“Bfactor”)” function. Setting as sse=NULL
could be enough to turn off the the marginal black/grey. On term of what
could represent since sse represent secondary structures it could be the
residues from the alpha(black box) and beta helix(grey box).

> **Q4**. What would be a better plot to compare across the different
> proteins?

A better plot to compare across different proteins would be one that is
able to see the three proteins on a single plot as its visualization and
data labeling could make it easier to observe the changes and
differences.

> **Q5**. Which proteins are more similar to each other in their
> B-factor trends. How could you quantify this?

To quantify it it will require to use a set of function as hclust, dist,
and rbind to crate a dendogram.

``` r
library(bio3d)
hc <- hclust( dist( rbind(s1.b, s2.b, s3.b) ) )
plot(hc)
```

![](HW6_files/figure-commonmark/unnamed-chunk-4-1.png)

Proteins that are more similar base on cluster dendogram is s1.b and
s3.b which are located at the height of 0. In contrast s2.b is located
around 250 height which set them more appart from s1.b and s2.b
proteins.

> **Q6**. How would you generalize the original code above to work with
> any set of input protein structures?

``` r
library(bio3d)
generate_graph <-function(id){
  z <- read.pdb(id)
  za <- trim.pdb(z, chain="A", elety="CA")
  z1.b <- za$atom$b
  plotb3(z1.b, sse=s1.chainA, typ="l", ylab="Bfactor")
}
```

> This new generalize function will allow us to simply put the protein
> code and generate automatically a graph on that protein.

``` r
library(bio3d)
generate_graph("4AKE")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmprEO4Lr/4AKE.pdb exists.
    Skipping download

![](HW6_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
generate_graph("1AKE")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmprEO4Lr/1AKE.pdb exists.
    Skipping download

       PDB has ALT records, taking A only, rm.alt=TRUE

![](HW6_files/figure-commonmark/unnamed-chunk-6-2.png)

``` r
generate_graph("1E4Y")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmprEO4Lr/1E4Y.pdb exists.
    Skipping download

![](HW6_files/figure-commonmark/unnamed-chunk-6-3.png)
