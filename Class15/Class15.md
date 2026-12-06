---
---
# Lab Class15 (Unix & AWS)
Carloa Arreola (Tss:200322184)

-ls: List files and directions -cd: Change directory (i.e. move from one
site to another) -mkdir: Make a new Dir (new foler) -less: pager -rm:
ReMove, i.e. delete BE CAREFUL!!!

> Q. can you list out all PDF files in your Downloads?

ls ~/Downloads/\*.pdf

> Q. Can I create a new dir in my ~/Downloads dir called pdfs

mkdir ~/Downloads/pdfs

> Q. Can I move all my Downloads pdf files to my new pdfs dir (i.e. tidy
> up all my PDF files)

Change the permissions on our AWS keyfile: chmod 400
“~/Downloads/BIMM143.cfarreola.pem”

# Save the key file to a shell variable KEY

KEY=“/Users/carlosarreolapedraza/Downloads/BIMM143.cfarreola.pem”
SERVER=“ubuntu@ec2-34-216-114-106.us-west-2.compute.amazonaws.com”

# Connect to remote machine

ssh -i \$Key \$Server

scp -i \$KEY \$Server

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

Wild card, it can matches anything

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The first 11 lines will be printed on the document rather than being
save on the file, which means \> is necessary so the code can be saved
without being sent to the terminal

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

Using two \>\> symbols on the command will cause the output will be
combine to the existing file. When we use \> the output will cause a
file to be created or overwritten while \>\> will cause the output will
cause the file to be sort of mix within the last output, an example is
the output from `grep -c ">" mm-first.fa` will show only two sequences,
and after using `>>` the output will show 4 sequences.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

To determine how many sequences are in the mm-second.fa file we have to
use the command `grep -c ">" mm-second.fa`, this will give us the exact
amount of sequences that can be found on the mm-second.fa file.

\#Loading TSV result in R studio

``` r
res <- read.delim("/Users/carlosarreolapedraza/Desktop/class15/mm-second.x.zebrafish.tsv", header=FALSE)
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
```

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

Most of the bitscores are between 125 and 375, and the closer they are
from bitscore 250 will have the highest count. Additionally larger
bitscores are rarely shown on the histogram which means that larger
bitscores are overall rare only scoring a tiny count. The six number
summary are Min.26.2, 1st Qu. 184.0, Median 225.0, Mean 223.3, 3rd Qu.
266.0, Max.897.0

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.5.2

``` r
ggplot(res, aes(bitscore)) + geom_histogram(bins = 30)
```

![](Class15_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

From the graph there inst a straightforward relationship between pident
and bitscore as most of the bitscore doesn’t stay on correlation between
a high or low pident. Although a small thing that can be notice is that
most of the pident and bitscore are between 20 and 60 pident, but there
is not a clear ascending or descending correlation.

``` r
ggplot(res, aes(pident, bitscore)) + geom_point()
```

![](Class15_files/figure-commonmark/unnamed-chunk-5-1.png)

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(pident *length, bitscore)) + 
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color ="red", se = FALSE) +
  xlab("Percent Identity * Alignment Length") +
  ylab("Bit Score")
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class15_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

E-values can range between high number up to tiny number which could
cause most of the sample to be close 0 which can be more challenging
when trying to compared between each sample on the graph. On the other
hand -log(evalues) can be easier to comapared as the values that are
spread along the y-axis by making the evalues higher number, and with
this change it can be easy to find significant samples on the graph.

``` r
ggplot(res, aes(pident *length, -log(evalue))) + 
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color ="red", se = FALSE) +
  xlab("Percent Identity * Aligment Length") +
  ylab("-log(E-value)")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](Class15_files/figure-commonmark/unnamed-chunk-7-1.png)
