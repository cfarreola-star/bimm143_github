---
---
<div id="quarto-document-content" class="content" role="main">

<div id="title-block-header" class="quarto-title-block default">

<div class="quarto-title">

# Class 09

</div>

<div class="quarto-title-meta">

<div>

<div class="quarto-title-meta-heading">

Author

</div>

<div class="quarto-title-meta-contents">

Carlos Arreola

</div>

</div>

</div>

</div>

<div id="pdb-statistics" class="section level2">

## PDB Statistics

The [PDB database](http://www.rcsb.org/) is the main repository of
biomolecular structure information. Lets have a look at the composition
of this database:

Visit PDB and click: Analyze \> PDB Statistics \> Experimental Method \>
Summary

We can “scrape” data from this page with the **datapasta** package that
we can install from CRAN `install.packages("datapasta")`

<div class="cell">

<div class="cell-output cell-output-stdout">

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208193 37686 14866         407              267
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23
    7      90    37 261546

</div>

</div>

<div class="cell">

<div id="cb2" class="sourceCode cell-code">

``` sourceCode
names(pdb)
```

</div>

<div class="cell-output cell-output-stdout">

    [1] "Molecular.Type"   "Xray"             "EM"               "NMR"             
    [5] "Integrative"      "Multiple.methods" "Neutron"          "Other"           
    [9] "Total"           

</div>

<div id="cb4" class="sourceCode cell-code">

``` sourceCode
head(pdb)
```

</div>

<div class="cell-output cell-output-stdout">

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23

</div>

</div>

> **Q1:** What percentage of structures in the PDB are solved by X-Ray
> and Electron Microscopy.

The cumulative percentage of structures in the PDB by X-ray and Electron
Microscopy is 94% of the total structures.

<div class="cell">

<div id="cb6" class="sourceCode cell-code">

``` sourceCode
#Proffesor
pdb$Total
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 224104  14807  17184   5184    244     23 261546

</div>

<div id="cb8" class="sourceCode cell-code">

``` sourceCode
pdb$Xray
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 184731  10716   9341   3216    178     11 208193

</div>

<div id="cb10" class="sourceCode cell-code">

``` sourceCode
pdb$EM
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 25754  4037  7520   347    27     1 37686

</div>

</div>

<div class="cell">

<div id="cb12" class="sourceCode cell-code">

``` sourceCode
# My attempt
c.t <- pdb$Molecular.Type == "Total"
tt<- pdb$Total[c.t]
xt<- pdb$Xray[c.t]
et<- pdb$EM[c.t]

XT<- (xt/tt)*100
ET<- (et/tt)*100

XT+ET
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 94.00985

</div>

</div>

> **Q2:** What proportion of structures in the PDB are protein?

<div class="cell">

<div id="cb14" class="sourceCode cell-code">

``` sourceCode
#Proffesor
prot.id<- pdb$Molecular.Type == "Protein (only)"
pt<-pdb$Total[prot.id]
pt
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 224104

</div>

</div>

<div class="cell">

<div id="cb16" class="sourceCode cell-code">

``` sourceCode
(pt/tt)*100
```

</div>

<div class="cell-output cell-output-stdout">

    [1] 85.68435

</div>

</div>

</div>

<div id="the-mol-star-viewer" class="section level1">

# The Mol-Star viewer

This viewer is embeded into many newer bionformatics database including
the PDB and UniProt. The viewer is also accessible from it’s homepage:
https://molstar.org

> **Q3:** Generate image of HIV-Pr

<div class="quarto-figure quarto-figure-center">

<figure class="figure">
<p><img src="1HSG.png" class="img-fluid figure-img" /></p>
<figcaption>The HIV-Pr dimer bound to a drug molecule</figcaption>
</figure>

</div>

HIV-Protease (or HIV-PR for short) is a critical HIV enzyme required for
virus replication. It is an Aspartal protease, which means it use Asp
aminoacid residue to cleave viral proteins.

<img src="1HSGM.png" class="img-fluid"
alt="The HIV-Pr dimer bound to a drug molecule" />
<img src="1HSGS.png" class="img-fluid"
alt="Molecular surface display showing bindning site/inhibitor fit" />
\## Bio3D in R

The **bio3d** package is for structural bioinformatics and allows us to
read structural data and perform bioninformatics analysis all within R
itself:

<div class="cell">

<div id="cb18" class="sourceCode cell-code">

``` sourceCode
library(bio3d)
hiv<- read.pdb("1hsg")
```

</div>

<div class="cell-output cell-output-stdout">

      Note: Accessing on-line PDB file

</div>

</div>

<div class="cell">

<div id="cb20" class="sourceCode cell-code">

``` sourceCode
hiv
```

</div>

<div class="cell-output cell-output-stdout">

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

</div>

</div>

<div class="cell">

<div id="cb22" class="sourceCode cell-code">

``` sourceCode
head(hiv$atom)
```

</div>

<div class="cell-output cell-output-stdout">

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

</div>

</div>

<div class="cell">

<div id="cb24" class="sourceCode cell-code">

``` sourceCode
pdbseq(hiv)
```

</div>

<div class="cell-output cell-output-stdout">

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

</div>

</div>

<div id="quick-structure-viz-in-r" class="section level3">

### Quick structure viz in R

We can use the new with the bio3d. view package to more easily view
structures quickly in R:

<div class="cell">

<div id="cb26" class="sourceCode cell-code">

``` sourceCode
library(bio3dview)
```

</div>

</div>

<div class="cell">

<div id="cb27" class="sourceCode cell-code">

``` sourceCode
view.pdb(hiv)
```

</div>

<div class="cell-output-display">

<div id="htmlwidget-db7d3335586e3ca531cf"
class="NGLVieweR html-widget html-fill-item"
style="width:100%;height:464px;">

</div>

</div>

</div>

<div class="cell">

<div id="cb28" class="sourceCode cell-code">

``` sourceCode
#Select our two ASP 25 amino acids
asp<- atom.select(hiv, resno=25)

##Draw them highlighted in Spacefill
view.pdb(hiv,
         highlight = asp,
         highlight.style = "spacefill")
```

</div>

<div class="cell-output-display">

<div id="htmlwidget-5c6c39ef98e04974504b"
class="NGLVieweR html-widget html-fill-item"
style="width:100%;height:464px;">

</div>

</div>

</div>

</div>

<div id="predict-the-dynamics-of-adk" class="section level2">

## Predict the dynamics of ADK

Lets read a new PDB structure of adenylate kinase and perform normal
mode analysis.

<div class="cell">

<div id="cb29" class="sourceCode cell-code">

``` sourceCode
adk<- read.pdb("6s36")
```

</div>

<div class="cell-output cell-output-stdout">

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

</div>

<div id="cb31" class="sourceCode cell-code">

``` sourceCode
m<- nma(adk)
```

</div>

<div class="cell-output cell-output-stdout">

     Building Hessian...        Done in 0.013 seconds.
     Diagonalizing Hessian...   Done in 0.259 seconds.

</div>

<div id="cb33" class="sourceCode cell-code">

``` sourceCode
plot(m)
```

</div>

<div class="cell-output-display">

<div>

<figure class="figure">
<p><img src="Class09_files/figure-html/unnamed-chunk-14-1.png"
class="img-fluid figure-img" width="672" /></p>
</figure>

</div>

</div>

</div>

Also make a little molecular moview (trajectory) for viewing in Mol-star

<div class="cell">

<div id="cb34" class="sourceCode cell-code">

``` sourceCode
mktrj(m, file="adk_dynamics.pdb")
```

</div>

</div>

<div class="cell">

<div id="cb35" class="sourceCode cell-code">

``` sourceCode
view.nma(m)
```

</div>

<div class="cell-output-display">

<div id="htmlwidget-9142374e0ab291b220b0"
class="NGLVieweR html-widget html-fill-item"
style="width:100%;height:464px;">

</div>

</div>

</div>

</div>

</div>

</div>
