---
---
<div id="quarto-document-content" class="content" role="main">

<div id="title-block-header" class="quarto-title-block default">

<div class="quarto-title">

# Class10

</div>

<div class="quarto-title-meta">

<div>

<div class="quarto-title-meta-heading">

Author

</div>

<div class="quarto-title-meta-contents">

Carlos Arreola(Tss-200322184)

</div>

</div>

</div>

</div>

<div id="importing-candy-data" class="section level2">

## Importing candy data

<div class="cell">

<div id="cb1" class="sourceCode cell-code">

``` sourceCode
candy_file <- "https://raw.githubusercontent.com/fivethirtyeight/data/master/candy-power-ranking/candy-data.csv"

candy = read.csv(candy_file, row.names = 1)
head(candy)
```

</div>

<div class="cell-output cell-output-stdout">

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

</div>

</div>

\##What is in the dataset? \>**Q1.** How many different candy types are
in this dataset?

<div class="cell">

<div id="cb3" class="sourceCode cell-code">

``` sourceCode
length(candy)
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 12

</div>

</div>

> **Q2.** How many fruity candy types are in the dataset?

<div class="cell">

<div id="cb5" class="sourceCode cell-code">

``` sourceCode
table(candy$fruity == "1")
```

</div>

<div class="cell-output cell-output-stdout">

    FALSE  TRUE 
       47    38 

</div>

</div>

\##What is your favorite candy

<div class="cell">

<div id="cb7" class="sourceCode cell-code">

``` sourceCode
candy["Twix", ]$winpercent
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 81.64291

</div>

</div>

<div class="cell">

<div id="cb9" class="sourceCode cell-code">

``` sourceCode
library(dplyr)
```

</div>

<div class="cell-output cell-output-stderr">

    Warning: package 'dplyr' was built under R version 4.5.2

</div>

<div class="cell-output cell-output-stderr">

    Attaching package: 'dplyr'

</div>

<div class="cell-output cell-output-stderr">

    The following objects are masked from 'package:stats':

        filter, lag

</div>

<div class="cell-output cell-output-stderr">

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

</div>

<div id="cb14" class="sourceCode cell-code">

``` sourceCode
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

</div>

<div class="cell-output cell-output-stdout">

         winpercent
    Twix   81.64291

</div>

</div>

> **Q3.** What is your favorite candy (other than Twix) in the dataset
> and what is it’s winpercent value?

<div class="cell">

<div id="cb16" class="sourceCode cell-code">

``` sourceCode
#rownames(candy)
rownames(candy)
```

</div>

<div class="cell-output cell-output-stdout">

     [1] "100 Grand"                   "3 Musketeers"               
     [3] "One dime"                    "One quarter"                
     [5] "Air Heads"                   "Almond Joy"                 
     [7] "Baby Ruth"                   "Boston Baked Beans"         
     [9] "Candy Corn"                  "Caramel Apple Pops"         
    [11] "Charleston Chew"             "Chewey Lemonhead Fruit Mix" 
    [13] "Chiclets"                    "Dots"                       
    [15] "Dum Dums"                    "Fruit Chews"                
    [17] "Fun Dip"                     "Gobstopper"                 
    [19] "Haribo Gold Bears"           "Haribo Happy Cola"          
    [21] "Haribo Sour Bears"           "Haribo Twin Snakes"         
    [23] "Hershey's Kisses"            "Hershey's Krackel"          
    [25] "Hershey's Milk Chocolate"    "Hershey's Special Dark"     
    [27] "Jawbusters"                  "Junior Mints"               
    [29] "Kit Kat"                     "Laffy Taffy"                
    [31] "Lemonhead"                   "Lifesavers big ring gummies"
    [33] "Peanut butter M&M's"         "M&M's"                      
    [35] "Mike & Ike"                  "Milk Duds"                  
    [37] "Milky Way"                   "Milky Way Midnight"         
    [39] "Milky Way Simply Caramel"    "Mounds"                     
    [41] "Mr Good Bar"                 "Nerds"                      
    [43] "Nestle Butterfinger"         "Nestle Crunch"              
    [45] "Nik L Nip"                   "Now & Later"                
    [47] "Payday"                      "Peanut M&Ms"                
    [49] "Pixie Sticks"                "Pop Rocks"                  
    [51] "Red vines"                   "Reese's Miniatures"         
    [53] "Reese's Peanut Butter cup"   "Reese's pieces"             
    [55] "Reese's stuffed with pieces" "Ring pop"                   
    [57] "Rolo"                        "Root Beer Barrels"          
    [59] "Runts"                       "Sixlets"                    
    [61] "Skittles original"           "Skittles wildberry"         
    [63] "Nestle Smarties"             "Smarties candy"             
    [65] "Snickers"                    "Snickers Crisper"           
    [67] "Sour Patch Kids"             "Sour Patch Tricksters"      
    [69] "Starburst"                   "Strawberry bon bons"        
    [71] "Sugar Babies"                "Sugar Daddy"                
    [73] "Super Bubble"                "Swedish Fish"               
    [75] "Tootsie Pop"                 "Tootsie Roll Juniors"       
    [77] "Tootsie Roll Midgies"        "Tootsie Roll Snack Bars"    
    [79] "Trolli Sour Bites"           "Twix"                       
    [81] "Twizzlers"                   "Warheads"                   
    [83] "Welch's Fruit Snacks"        "Werther's Original Caramel" 
    [85] "Whoppers"                   

</div>

</div>

<div class="cell">

<div id="cb18" class="sourceCode cell-code">

``` sourceCode
candy["Milky Way",]$winpercent
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 73.09956

</div>

<div id="cb20" class="sourceCode cell-code">

``` sourceCode
candy["Reese's Miniatures",]$winpercent
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 81.86626

</div>

</div>

> **Q4.** What is the winpercent value for “Kit Kat”?

<div class="cell">

<div id="cb22" class="sourceCode cell-code">

``` sourceCode
candy["Kit Kat",]$winpercent
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 76.7686

</div>

</div>

> **Q5.** What is the winpercent value for “Tootsie Roll Snack Bars”?

<div class="cell">

<div id="cb24" class="sourceCode cell-code">

``` sourceCode
candy["Tootsie Roll Snack Bars",]$winpercent
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 49.6535

</div>

</div>

> **Q6.** Is there any variable/column that looks to be on a different
> scale to the majority of the other columns in the dataset?

<div class="cell">

<div id="cb26" class="sourceCode cell-code">

``` sourceCode
skimr::skim(candy)
```

</div>

<div class="cell-output-display">

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

</div>

</div>

> **Q7.** What do you think a zero and one represent for the
> candy\$chocolate column?

It represent the lack of chocolate in the candy, if the value is 0 it
means the candy does not contain any chocolate as an ingridient but if
the value is 1 then it contains chocolate

<div class="cell">

<div id="cb27" class="sourceCode cell-code">

``` sourceCode
candy$chocolate
```

</div>

<div class="cell-output cell-output-stdout">

     [1] 1 1 0 0 0 1 1 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 0 1 1 0 0 0 1 1 0 1 1 1
    [39] 1 1 1 0 1 1 0 0 0 1 0 0 0 1 1 1 1 0 1 0 0 1 0 0 1 0 1 1 0 0 0 0 0 0 0 0 1 1
    [77] 1 1 0 1 0 0 0 0 1

</div>

</div>

\#Exploratory Analysis

> **Q8.** Plot a histogram of winpercent values using both base R and
> ggplot2.

We can use “base R” `hist()` or **ggplot2** \`geom_histogram() here:

<div class="cell">

<div id="cb29" class="sourceCode cell-code">

``` sourceCode
#rownames(candy)
hist(candy$winpercent)
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-12-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

<div class="cell">

<div id="cb30" class="sourceCode cell-code">

``` sourceCode
library("ggplot2")
```

</div>

<div class="cell-output cell-output-stderr">

    Warning: package 'ggplot2' was built under R version 4.5.2

</div>

<div id="cb32" class="sourceCode cell-code">

``` sourceCode
ggplot(candy) +
  aes(winpercent) + 
  geom_histogram(bins=12, fill="lightblue", col = "black") +
  theme_bw()
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-13-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q9.** Is the distribution of winpercent values symmetrical?

The distribution of the winpercent value is not symterical

> **Q10.** Is the center of the distribution above or below 50%?

Above 50% just by a low amount

<div class="cell">

<div id="cb33" class="sourceCode cell-code">

``` sourceCode
mean(candy$winpercent)
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 50.31676

</div>

</div>

<div class="cell">

<div id="cb35" class="sourceCode cell-code">

``` sourceCode
summary(candy$winpercent)
```

</div>

<div class="cell-output cell-output-stdout">

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

</div>

</div>

> **Q11.** On average is chocolate candy higher or lower ranked than
> fruit candy?

On average the chocolate candy is higher ranked than the fruity candy

<div class="cell">

<div id="cb37" class="sourceCode cell-code">

``` sourceCode
choc.inds<- as.logical(candy$chocolate)
choc.win<- candy[choc.inds,]$winpercent

summary(choc.win)
```

</div>

<div class="cell-output cell-output-stdout">

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

</div>

</div>

<div class="cell">

<div id="cb39" class="sourceCode cell-code">

``` sourceCode
fruit.inds<- as.logical(candy$fruity)
fruit.win<- candy[fruit.inds,]$winpercent

summary(fruit.win)
```

</div>

<div class="cell-output cell-output-stdout">

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

</div>

</div>

> **Q12.** Is this difference statistically significant?

We can do a t.test of the `fruit.win` and `choc.win` vector to see if
the difference in the means is significant:

<div class="cell">

<div id="cb41" class="sourceCode cell-code">

``` sourceCode
t.test(choc.win, fruit.win)
```

</div>

<div class="cell-output cell-output-stdout">

        Welch Two Sample t-test

    data:  choc.win and fruit.win
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

</div>

</div>

Chocolate statistically more popular than fruity as observed by mean and
a p-value

\##Overall Candy Ranking \>**Q13.** What are the five least liked candy
types in this set?

<div class="cell">

<div id="cb43" class="sourceCode cell-code">

``` sourceCode
head(candy[order(candy$winpercent), ], n=5)
```

</div>

<div class="cell-output cell-output-stdout">

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

</div>

</div>

> **Q14.** What are the top 5 all time favorite candy types out of this
> set?

<div class="cell">

<div id="cb45" class="sourceCode cell-code">

``` sourceCode
tail(candy[order(candy$winpercent), ], n=5)
```

</div>

<div class="cell-output cell-output-stdout">

                              chocolate fruity caramel peanutyalmondy nougat
    Snickers                          1      0       1              1      1
    Kit Kat                           1      0       0              0      0
    Twix                              1      0       1              0      0
    Reese's Miniatures                1      0       0              1      0
    Reese's Peanut Butter cup         1      0       0              1      0
                              crispedricewafer hard bar pluribus sugarpercent
    Snickers                                 0    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Twix                                     1    0   1        0        0.546
    Reese's Miniatures                       0    0   0        0        0.034
    Reese's Peanut Butter cup                0    0   0        0        0.720
                              pricepercent winpercent
    Snickers                         0.651   76.67378
    Kit Kat                          0.511   76.76860
    Twix                             0.906   81.64291
    Reese's Miniatures               0.279   81.86626
    Reese's Peanut Butter cup        0.651   84.18029

</div>

</div>

> **Q15.** Make a first barplot of candy ranking based on winpercent
> values.

<div class="cell">

<div id="cb47" class="sourceCode cell-code">

``` sourceCode
library("ggplot2")

ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-21-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q16.** This is quite ugly, use the reorder() function to get the
> bars sorted by winpercent?

<div class="cell">

<div id="cb48" class="sourceCode cell-code">

``` sourceCode
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col()
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-22-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

\##Time to add some useful color

<div class="cell">

<div id="cb49" class="sourceCode cell-code">

``` sourceCode
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "pink"
my_cols
```

</div>

<div class="cell-output cell-output-stdout">

     [1] "brown"     "brown"     "black"     "black"     "pink"      "brown"    
     [7] "brown"     "black"     "black"     "pink"      "brown"     "pink"     
    [13] "pink"      "pink"      "pink"      "pink"      "pink"      "pink"     
    [19] "pink"      "black"     "pink"      "pink"      "chocolate" "brown"    
    [25] "brown"     "brown"     "pink"      "chocolate" "brown"     "pink"     
    [31] "pink"      "pink"      "chocolate" "chocolate" "pink"      "chocolate"
    [37] "brown"     "brown"     "brown"     "brown"     "brown"     "pink"     
    [43] "brown"     "brown"     "pink"      "pink"      "brown"     "chocolate"
    [49] "black"     "pink"      "pink"      "chocolate" "chocolate" "chocolate"
    [55] "chocolate" "pink"      "chocolate" "black"     "pink"      "chocolate"
    [61] "pink"      "pink"      "chocolate" "pink"      "brown"     "brown"    
    [67] "pink"      "pink"      "pink"      "pink"      "black"     "black"    
    [73] "pink"      "pink"      "pink"      "chocolate" "chocolate" "brown"    
    [79] "pink"      "brown"     "pink"      "pink"      "pink"      "black"    
    [85] "chocolate"

</div>

</div>

<div class="cell">

<div id="cb51" class="sourceCode cell-code">

``` sourceCode
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-24-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q17.** What is the worst ranked chocolate candy?

Worst ranked chocolate candy is Sixlets

> **Q18.** What is the best ranked fruity candy?

Best ranked fruity candy is Starburst

\##Taking a look at pricepercent

<div class="cell">

<div id="cb52" class="sourceCode cell-code">

``` sourceCode
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

</div>

<div class="cell-output cell-output-stderr">

    Warning: ggrepel: 50 unlabeled data points (too many overlaps). Consider
    increasing max.overlaps

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-25-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q19.** Which candy type is the highest ranked in terms of winpercent
> for the least money - i.e. offers the most bang for your buck?

Resses miniatures will have the highest ranked winpercent for the least
money

> **Q20.** What are the top 5 most expensive candy types in the dataset
> and of these which is the least popular?

Most expensive candies are NIK L NIP, Ring Pop, Nestle Smarties, Mr good
Bar, and Milky way. The most expensive and least liked is NIK L NIP.

\##Exploring the correlation structure

<div class="cell">

<div id="cb54" class="sourceCode cell-code">

``` sourceCode
library(corrplot)
```

</div>

<div class="cell-output cell-output-stderr">

    corrplot 0.95 loaded

</div>

<div id="cb56" class="sourceCode cell-code">

``` sourceCode
cij <- cor(candy)
corrplot(cij)
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-26-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q22.** Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Fruity and chocolates, also pluribus and bars.

> **Q23.** Use your corrplot result to make a prediction: which
> variables do you expect will have the largest contributions
> (i.e. loadings) to PC1 (i.e., drive the most separation between
> candies along the first principal component)?

Both chocolate and fruity will have the largets contribution to PC1,
both are the most negatively correlate candies so if another candy like
bar is positively correlated to chocolate, then both candies will be on
one side opposite to fruity.

\##Principal Component Analysis

<div class="cell">

<div id="cb57" class="sourceCode cell-code">

``` sourceCode
pca <- prcomp(candy, scale=T)
summary(pca)
```

</div>

<div class="cell-output cell-output-stdout">

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

</div>

</div>

<div class="cell">

<div id="cb59" class="sourceCode cell-code">

``` sourceCode
plot(pca$x[,1:2])
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-28-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

<div class="cell">

<div id="cb60" class="sourceCode cell-code">

``` sourceCode
plot(pca$x[,1:2], col=my_cols, pch=16)
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-29-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

<div class="cell">

<div id="cb61" class="sourceCode cell-code">

``` sourceCode
my_data <- cbind(candy, pca$x[,1:3])
```

</div>

</div>

<div class="cell">

<div id="cb62" class="sourceCode cell-code">

``` sourceCode
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols, pch=16)

p
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-31-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

<div class="cell">

<div id="cb63" class="sourceCode cell-code">

``` sourceCode
library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption="Data from 538")
```

</div>

<div class="cell-output cell-output-stderr">

    Warning: ggrepel: 39 unlabeled data points (too many overlaps). Consider
    increasing max.overlaps

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-32-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

<div class="cell">

<div id="cb65" class="sourceCode cell-code">

``` sourceCode
library(plotly)
```

</div>

<div class="cell-output cell-output-stderr">

    Warning: package 'plotly' was built under R version 4.5.2

</div>

<div class="cell-output cell-output-stderr">

    Attaching package: 'plotly'

</div>

<div class="cell-output cell-output-stderr">

    The following object is masked from 'package:ggplot2':

        last_plot

</div>

<div class="cell-output cell-output-stderr">

    The following object is masked from 'package:stats':

        filter

</div>

<div class="cell-output cell-output-stderr">

    The following object is masked from 'package:graphics':

        layout

</div>

</div>

<div class="cell">

<div id="cb71" class="sourceCode cell-code">

``` sourceCode
ggplotly(p)
```

</div>

<div class="cell-output-display">

<div id="htmlwidget-9a08ebfc6a47544aef99"
class="plotly html-widget html-fill-item"
style="width:100%;height:464px;">

</div>

</div>

</div>

<div class="cell">

<div id="cb72" class="sourceCode cell-code">

``` sourceCode
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col()
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-35-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q24.** Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

The strongest picks from PC1 in positive direction are fruity, pluribus
and hard. This make sense as the relationship with the most negative is
their negative correlation. An example is that the highest PC1 value is
fruity and the most negative PC1 value is chocolate. This relation ship
was observed on the corrplot graph which showcase the negative
relationship between candy and in this graph the same relationship is
observed.

<div class="cell">

<div id="cb73" class="sourceCode cell-code">

``` sourceCode
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col() +
  ylab("")
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class10_files/figure-html/unnamed-chunk-36-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

> **Q25.** Based on your exploratory analysis, correlation findings, and
> PCA results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

Base on all the findings to make a winninng candy you must avoid using
fruity, pluribus and hard candies. This conclusion is mainly driven by
the corrplot and price vs winpercent graphs as both of them show how
chocolate candies tend to sell well compared to fruity candies with the
other characterisitcs, in the corrplot the correlation between details
is more clear so characteristics with higher PC1 values will be less
sell candy, and a more negative PC1 candy will become a more winning
candy.

</div>

</div>
