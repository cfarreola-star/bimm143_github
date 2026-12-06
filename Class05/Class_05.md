---
---
# Class 5: Data Viz with ggplot
Carlos (TSS: 200322184)

- [Background](#background)
- [Lets add some features (more
  layers)](#lets-add-some-features-more-layers)
- [Gene Expression Plot](#gene-expression-plot)
  - [Limit to 1997 and 2007](#limit-to-1997-and-2007)

## Background

There are many *graphic systems* in R for making plots and figures.
These include **“base R graphics”** like the `plot()` and add-on
packages like **ggplot2**

Let’s compare how we make a simple graph with these two systems

We can use the in-built `cars` dataset:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

A base R plot:

``` r
plot(cars)
```

![](Class_05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now for **ggplot2**.

Before I can use ggplot2 I need to install it on my computer. To do this
we can use the function `install.packages("ggplot2")`

> **N.B.** We never run an `install.packages()` in our quarto doc (we
> run it in our R console) as it would re-install the package every time
> I render my document

Once installed we still need to load up the packafe into our R session.
We do this with a `library()` call

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.5.2

``` r
ggplot(cars)
```

![](Class_05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 inputs:

- the **data** (a data.frame of the stuff we want to plot)
- the **aesthetics** (how thr data maps to the plot),
- the **geom** layer (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(cars) +
  aes(x=speed, y=dist) +
  geom_point()
```

![](Class_05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Lets add some features (more layers)

Let’s add a trend line that shows the relationship between `speed` and
`distances`:

``` r
ggplot(cars) + 
  aes(x=speed, y=dist) + 
  geom_point() +
  geom_smooth()
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](Class_05_files/figure-commonmark/unnamed-chunk-5-1.png)

More linear plot with names

``` r
ggplot(cars) + 
  aes(x=speed, y=dist) + 
  geom_point() +
  geom_smooth(method = "lm", se=FALSE) +
  theme_bw() +
  labs(x="Speed (MPH",
       y= "Stopping Distance (ft)",
       title="Stopping distance of some old cars")
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class_05_files/figure-commonmark/unnamed-chunk-6-1.png)

## Gene Expression Plot

Fist we will read some expression data for the effects of a GLP-1 drug

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
ggplot(genes) + 
  aes(x=Condition1, y=Condition2, col=State) + 
  geom_point() + scale_colour_manual( values=c("blue","gray","red") ) +
theme_bw() + 
labs(x= "No drug",
     y="Drug",
     title="GLP-1 Inhibitor Effects on Gene Expression")
```

![](Class_05_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Use the nrow() function to find out how many genes are in this
> dataset. What is your answer?

``` r
nrow(genes)
```

    [1] 5196

> Q. Use the colnames() function and the ncol() function on the genes
> data frame to find out what the column names are (we will need these
> later) and how many columns there are. How many columns did you find?

``` r
colnames(genes)
```

    [1] "Gene"       "Condition1" "Condition2" "State"     

``` r
ncol(genes)
```

    [1] 4

> Q. Use the table() function on the State column of this data.frame to
> find out how many ‘up’ regulated genes there are. What is your answer?

``` r
table(genes$State)
```


          down unchanging         up 
            72       4997        127 

> Q. Using your values above and 2 significant figures. What fraction of
> total genes is up-regulated in this dataset?

``` r
n.total <- nrow(genes)
n.up <- sum(genes$State =="up")

round( (n.up/n.total*100), 2) 
```

    [1] 2.44

\#Going Further

Here we read the famous *gapmider* dataset:

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> Q. How many entries are in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. How many different “country” values are in this dataset?

``` r
length( table(gapminder$country))
```

    [1] 142

``` r
length( unique(gapminder$country))
```

    [1] 142

Let’s make our first plot:

``` r
ggplot(gapminder) + 
  aes(x=gdpPercap, y=lifeExp) +
  geom_point(alpha=0.2)
```

![](Class_05_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
ggplot(gapminder) + 
  aes(x=gdpPercap, y=lifeExp, col=continent) +
  geom_point()
```

![](Class_05_files/figure-commonmark/unnamed-chunk-18-1.png)

One useful layer we can add to explore big datasets like this is called
“faceting”

``` r
ggplot(gapminder) + 
  aes(x=gdpPercap, y=lifeExp, col=continent) +
  geom_point() +
  facet_wrap(~continent)
```

![](Class_05_files/figure-commonmark/unnamed-chunk-19-1.png)

### Limit to 1997 and 2007

We can install and use the **dplyr** package to help us “filter” the
full dataset down to a smaller subset that only includes the years we
want.

First we need to run `install.packages("dplyr")` and the load it with
`library(dyplyr)`.

``` r
library(dplyr)
```

    Warning: package 'dplyr' was built under R version 4.5.2


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
filter(gapminder, year==2007, country=="Mexico")
```

      country continent year lifeExp       pop gdpPercap
    1  Mexico  Americas 2007  76.195 108700891  11977.57

``` r
filter(gapminder, year==1977, country=="Mexico")
```

      country continent year lifeExp      pop gdpPercap
    1  Mexico  Americas 1977  65.032 63759976  7674.929

``` r
#gapminder$year
```

> Q. Make a histogram of lifeEXP fill color by continent

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill=continent) +
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class_05_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill=continent) +
  geom_boxplot()
```

![](Class_05_files/figure-commonmark/unnamed-chunk-22-1.png)
