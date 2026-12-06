---
---
# Class11: Protein Structure Prediction with AlphaFold
Carlos Arreola(Tss-200322184)

# Backround

Three AlphaFold2 prediction were run which were HIV-PR Monomer, HIV-PR
Dimer, and My Find a Gene (CRY1). This will be useful to make diagnostic
plot that can be use to interpret results and reliability.

# 1. HIV-PR Monomer

## Read the AF models

``` r
results_pr <- "HIVPr_94b5b_0" 
```

``` r
pdb_files <- list.files(path=results_pr,
                        pattern="*.pdb",
                        full.names = TRUE)

basename(pdb_files)
```

    [1] "HIVPr_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIVPr_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIVPr_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIVPr_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIVPr_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIVPr_94b5b_0/HIVPr_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIVPr_94b5   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIVPr_94b5   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIVPr_94b5   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIVPr_94b5   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIVPr_94b5   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]HIVPr_94b5   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIVPr_94b5   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIVPr_94b5   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIVPr_94b5   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIVPr_94b5   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

## RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.229

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-5-1.png)

## RMSF

``` r
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
core <- core.find(pdbs)
```

     core size 98 of 99  vol = 2.229 
     core size 97 of 99  vol = 1.918 
     core size 96 of 99  vol = 1.68 
     core size 95 of 99  vol = 1.434 
     core size 94 of 99  vol = 1.175 
     core size 93 of 99  vol = 0.942 
     core size 92 of 99  vol = 0.72 
     core size 91 of 99  vol = 0.497 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 92 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     2   3      2
    2     7  96     90

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb)
```

    Warning in plotb3(rf, sse = pdb): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

![](Class11_files/figure-commonmark/unnamed-chunk-10-1.png)

## Residue Conservation

``` r
aln_file <- list.files(path=results_pr,
                       pattern=".a3m$",
                        full.names = TRUE)
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 5397  132

``` r
sim <- conserv(aln)
```

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](Class11_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99]), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

## AF Scores

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb, ylab = "pLDDT")
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb, ylab = "pLDDT"):
    Length of input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
library(jsonlite)

pae_files <- list.files(path=results_pr,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"    

``` r
pae1$max_pae
```

    [1] 15.85156

``` r
pae5$max_pae
```

    [1] 19.53125

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](Class11_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-24-1.png)

# 2. HIV-PR Dimer

## Read the AF models

``` r
results_dir <- "HIVPrDimer_23119" 
```

``` r
pdb_files <- list.files(path=results_dir,
                        pattern="*.pdb",
                        full.names = TRUE)

basename(pdb_files)
```

    [1] "HIVPrDimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIVPrDimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIVPrDimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIVPrDimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIVPrDimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIVPrDimer_23119/HIVPrDimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIVPrDimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIVPrDimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIVPrDimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIVPrDimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIVPrDimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]HIVPrDimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]HIVPrDimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]HIVPrDimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]HIVPrDimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]HIVPrDimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]HIVPrDimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]HIVPrDimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]HIVPrDimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]HIVPrDimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]HIVPrDimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]HIVPrDimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIVPrDimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIVPrDimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIVPrDimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIVPrDimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

## RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

``` r
range(rd)
```

    [1]  0.000 14.036

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-29-1.png)

## RMSF

``` r
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmpF1ywqi/1hsg.pdb exists.
    Skipping download

``` r
core <- core.find(pdbs)
```

     core size 197 of 198  vol = 6102.496 
     core size 196 of 198  vol = 5953.239 
     core size 195 of 198  vol = 5632.774 
     core size 194 of 198  vol = 5039.418 
     core size 193 of 198  vol = 4136.424 
     core size 192 of 198  vol = 3580.883 
     core size 191 of 198  vol = 3278.11 
     core size 190 of 198  vol = 3110.405 
     core size 189 of 198  vol = 3004.41 
     core size 188 of 198  vol = 2864.305 
     core size 187 of 198  vol = 2742.172 
     core size 186 of 198  vol = 2682.1 
     core size 185 of 198  vol = 2634.48 
     core size 184 of 198  vol = 2586.087 
     core size 183 of 198  vol = 2542.99 
     core size 182 of 198  vol = 2497.183 
     core size 181 of 198  vol = 2452.149 
     core size 180 of 198  vol = 2418.94 
     core size 179 of 198  vol = 2363.066 
     core size 178 of 198  vol = 2308.88 
     core size 177 of 198  vol = 2260.118 
     core size 176 of 198  vol = 2213.219 
     core size 175 of 198  vol = 2153.254 
     core size 174 of 198  vol = 2097.039 
     core size 173 of 198  vol = 2043.588 
     core size 172 of 198  vol = 1951.543 
     core size 171 of 198  vol = 1853.645 
     core size 170 of 198  vol = 1757.987 
     core size 169 of 198  vol = 1699.31 
     core size 168 of 198  vol = 1604.727 
     core size 167 of 198  vol = 1573.997 
     core size 166 of 198  vol = 1529.914 
     core size 165 of 198  vol = 1481.156 
     core size 164 of 198  vol = 1438.478 
     core size 163 of 198  vol = 1396.071 
     core size 162 of 198  vol = 1355.058 
     core size 161 of 198  vol = 1300.522 
     core size 160 of 198  vol = 1246.518 
     core size 159 of 198  vol = 1197.705 
     core size 158 of 198  vol = 1150.918 
     core size 157 of 198  vol = 1079.378 
     core size 156 of 198  vol = 1014.895 
     core size 155 of 198  vol = 975.622 
     core size 154 of 198  vol = 935.221 
     core size 153 of 198  vol = 878.612 
     core size 152 of 198  vol = 827.066 
     core size 151 of 198  vol = 790.402 
     core size 150 of 198  vol = 755.775 
     core size 149 of 198  vol = 725.903 
     core size 148 of 198  vol = 696.82 
     core size 147 of 198  vol = 669.48 
     core size 146 of 198  vol = 635.627 
     core size 145 of 198  vol = 610.574 
     core size 144 of 198  vol = 585.167 
     core size 143 of 198  vol = 565.415 
     core size 142 of 198  vol = 544.262 
     core size 141 of 198  vol = 516.155 
     core size 140 of 198  vol = 493.254 
     core size 139 of 198  vol = 467.763 
     core size 138 of 198  vol = 443.213 
     core size 137 of 198  vol = 421.871 
     core size 136 of 198  vol = 393.337 
     core size 135 of 198  vol = 371.657 
     core size 134 of 198  vol = 350.389 
     core size 133 of 198  vol = 331.759 
     core size 132 of 198  vol = 308.017 
     core size 131 of 198  vol = 286.664 
     core size 130 of 198  vol = 263.444 
     core size 129 of 198  vol = 242.212 
     core size 128 of 198  vol = 224.06 
     core size 127 of 198  vol = 209.18 
     core size 126 of 198  vol = 197.377 
     core size 125 of 198  vol = 181.829 
     core size 124 of 198  vol = 165.417 
     core size 123 of 198  vol = 156.178 
     core size 122 of 198  vol = 151.045 
     core size 121 of 198  vol = 143.206 
     core size 120 of 198  vol = 134.052 
     core size 119 of 198  vol = 123.439 
     core size 118 of 198  vol = 115.269 
     core size 117 of 198  vol = 107.761 
     core size 116 of 198  vol = 97.724 
     core size 115 of 198  vol = 88.935 
     core size 114 of 198  vol = 83.299 
     core size 113 of 198  vol = 76.802 
     core size 112 of 198  vol = 70.515 
     core size 111 of 198  vol = 63.899 
     core size 110 of 198  vol = 56.188 
     core size 109 of 198  vol = 50.423 
     core size 108 of 198  vol = 42.77 
     core size 107 of 198  vol = 39.553 
     core size 106 of 198  vol = 36.179 
     core size 105 of 198  vol = 32.346 
     core size 104 of 198  vol = 29.763 
     core size 103 of 198  vol = 28.569 
     core size 102 of 198  vol = 23.616 
     core size 101 of 198  vol = 20.201 
     core size 100 of 198  vol = 18.142 
     core size 99 of 198  vol = 17.719 
     core size 98 of 198  vol = 15.76 
     core size 97 of 198  vol = 16.814 
     core size 96 of 198  vol = 11.912 
     core size 95 of 198  vol = 6.95 
     core size 94 of 198  vol = 4.884 
     core size 93 of 198  vol = 3.642 
     core size 92 of 198  vol = 3.016 
     core size 91 of 198  vol = 2.451 
     core size 90 of 198  vol = 1.911 
     core size 89 of 198  vol = 1.368 
     core size 88 of 198  vol = 1.042 
     core size 87 of 198  vol = 0.791 
     core size 86 of 198  vol = 0.6 
     core size 85 of 198  vol = 0.471 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 86 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     9  50     42
    2    52  95     44

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb)
abline(v=100, col="gray", ylab="RMSF")
```

![](Class11_files/figure-commonmark/unnamed-chunk-34-1.png)

## Residue Conservation

``` r
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 5397  132

``` r
sim <- conserv(aln)
```

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](Class11_files/figure-commonmark/unnamed-chunk-38-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99], sim[1:99]), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

## AF Scores

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb, ylab = "pLDDT")
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-41-1.png)

``` r
library(jsonlite)

pae_files <- list.files(path=results_dir,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"     "iptm"    "ipsae"   "pdockq" 
    [8] "pdockq2"

``` r
pae1$max_pae
```

    [1] 12.52344

``` r
pae5$max_pae
```

    [1] 30.10938

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](Class11_files/figure-commonmark/unnamed-chunk-46-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-47-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-48-1.png)

# 3. My Find a Gene (CRY1)

## Read the AF models

``` r
results_cr <- "FindAGene_CRY1_d3ff1" 
```

``` r
pdb_files <- list.files(path=results_cr,
                        pattern="*.pdb",
                        full.names = TRUE)

basename(pdb_files)
```

    [1] "FindAGene_CRY1_d3ff1_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb"
    [2] "FindAGene_CRY1_d3ff1_unrelaxed_rank_002_alphafold2_ptm_model_2_seed_000.pdb"
    [3] "FindAGene_CRY1_d3ff1_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb"
    [4] "FindAGene_CRY1_d3ff1_unrelaxed_rank_004_alphafold2_ptm_model_4_seed_000.pdb"
    [5] "FindAGene_CRY1_d3ff1_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_002_alphafold2_ptm_model_2_seed_000.pdb
    FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb
    FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_004_alphafold2_ptm_model_4_seed_000.pdb
    FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_002_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 3   name: FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 4   name: FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_004_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 5   name: FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]FindAGene_   MAHVSIHWFRKGLRLHDNPALLAAMKNSAEIYPIFILDPWFPKNMQVSIN
    [Truncated_Name:2]FindAGene_   MAHVSIHWFRKGLRLHDNPALLAAMKNSAEIYPIFILDPWFPKNMQVSIN
    [Truncated_Name:3]FindAGene_   MAHVSIHWFRKGLRLHDNPALLAAMKNSAEIYPIFILDPWFPKNMQVSIN
    [Truncated_Name:4]FindAGene_   MAHVSIHWFRKGLRLHDNPALLAAMKNSAEIYPIFILDPWFPKNMQVSIN
    [Truncated_Name:5]FindAGene_   MAHVSIHWFRKGLRLHDNPALLAAMKNSAEIYPIFILDPWFPKNMQVSIN
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]FindAGene_   RWRFLIESLKDLDESPKKLNSRLFVVRGRPAEVFPELFTKWKVTRLAFEV
    [Truncated_Name:2]FindAGene_   RWRFLIESLKDLDESPKKLNSRLFVVRGRPAEVFPELFTKWKVTRLAFEV
    [Truncated_Name:3]FindAGene_   RWRFLIESLKDLDESPKKLNSRLFVVRGRPAEVFPELFTKWKVTRLAFEV
    [Truncated_Name:4]FindAGene_   RWRFLIESLKDLDESPKKLNSRLFVVRGRPAEVFPELFTKWKVTRLAFEV
    [Truncated_Name:5]FindAGene_   RWRFLIESLKDLDESPKKLNSRLFVVRGRPAEVFPELFTKWKVTRLAFEV
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]FindAGene_   DTEPYARRRDAEVVRLAAEHGVQVIQKVSHTLYDTERIIVENSGKAPLTY
    [Truncated_Name:2]FindAGene_   DTEPYARRRDAEVVRLAAEHGVQVIQKVSHTLYDTERIIVENSGKAPLTY
    [Truncated_Name:3]FindAGene_   DTEPYARRRDAEVVRLAAEHGVQVIQKVSHTLYDTERIIVENSGKAPLTY
    [Truncated_Name:4]FindAGene_   DTEPYARRRDAEVVRLAAEHGVQVIQKVSHTLYDTERIIVENSGKAPLTY
    [Truncated_Name:5]FindAGene_   DTEPYARRRDAEVVRLAAEHGVQVIQKVSHTLYDTERIIVENSGKAPLTY
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .         200 
    [Truncated_Name:1]FindAGene_   TRLQTLVASLGPPKQPVPAPKLEDMKDCCTPVKEDHDLEYGTPSYEELGQ
    [Truncated_Name:2]FindAGene_   TRLQTLVASLGPPKQPVPAPKLEDMKDCCTPVKEDHDLEYGTPSYEELGQ
    [Truncated_Name:3]FindAGene_   TRLQTLVASLGPPKQPVPAPKLEDMKDCCTPVKEDHDLEYGTPSYEELGQ
    [Truncated_Name:4]FindAGene_   TRLQTLVASLGPPKQPVPAPKLEDMKDCCTPVKEDHDLEYGTPSYEELGQ
    [Truncated_Name:5]FindAGene_   TRLQTLVASLGPPKQPVPAPKLEDMKDCCTPVKEDHDLEYGTPSYEELGQ
                                   ************************************************** 
                                 151        .         .         .         .         200 

                                 201        .      217 
    [Truncated_Name:1]FindAGene_   TPNCWASPLSRRETEAL
    [Truncated_Name:2]FindAGene_   TPNCWASPLSRRETEAL
    [Truncated_Name:3]FindAGene_   TPNCWASPLSRRETEAL
    [Truncated_Name:4]FindAGene_   TPNCWASPLSRRETEAL
    [Truncated_Name:5]FindAGene_   TPNCWASPLSRRETEAL
                                   ***************** 
                                 201        .      217 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 217 position columns (217 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

## RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 217 non NA positions

``` r
range(rd)
```

    [1] 0.000 0.607

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-53-1.png)

## RMSF

``` r
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/54/79z7h58j4jb3_4xl_76b4zzm0000gn/T//RtmpF1ywqi/1hsg.pdb exists.
    Skipping download

``` r
core <- core.find(pdbs)
```

     core size 216 of 217  vol = 2.347 
     core size 215 of 217  vol = 2.091 
     core size 214 of 217  vol = 1.895 
     core size 213 of 217  vol = 1.718 
     core size 212 of 217  vol = 1.525 
     core size 211 of 217  vol = 1.377 
     core size 210 of 217  vol = 1.282 
     core size 209 of 217  vol = 1.205 
     core size 208 of 217  vol = 1.131 
     core size 207 of 217  vol = 1.063 
     core size 206 of 217  vol = 1.004 
     core size 205 of 217  vol = 0.926 
     core size 204 of 217  vol = 0.877 
     core size 203 of 217  vol = 0.841 
     core size 202 of 217  vol = 0.806 
     core size 201 of 217  vol = 0.769 
     core size 200 of 217  vol = 0.736 
     core size 199 of 217  vol = 0.705 
     core size 198 of 217  vol = 0.656 
     core size 197 of 217  vol = 0.622 
     core size 196 of 217  vol = 0.588 
     core size 195 of 217  vol = 0.561 
     core size 194 of 217  vol = 0.54 
     core size 193 of 217  vol = 0.514 
     core size 192 of 217  vol = 0.485 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 193 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     1  42     42
    2    46 145    100
    3   153 153      1
    4   156 157      2
    5   159 198     40
    6   209 209      1
    7   211 217      7

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb)
```

    Warning in plotb3(rf, sse = pdb): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

![](Class11_files/figure-commonmark/unnamed-chunk-58-1.png)

## Residue Conservation

``` r
aln_file <- list.files(path=results_cr,
                       pattern=".a3m$",
                        full.names = TRUE)
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 8545  307

``` r
sim <- conserv(aln)
```

``` r
plotb3(sim[1:217],
       ylab="Conservation Score")
```

![](Class11_files/figure-commonmark/unnamed-chunk-62-1.png)

``` r
con <- consensus(aln, cutoff = 0.7)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "W" "-" "R" "-" "-" "L" "R" "-" "-" "D" "-"
     [19] "-" "-" "L" "-" "-" "A" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [217] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [235] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [253] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [271] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [289] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [307] "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:217], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

## AF Scores

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb, ylab = "pLDDT")
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb, ylab = "pLDDT"):
    Length of input 'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-65-1.png)

``` r
library(jsonlite)

pae_files <- list.files(path=results_cr,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"    

``` r
pae1$max_pae
```

    [1] 29.04688

``` r
pae5$max_pae
```

    [1] 29.71875

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](Class11_files/figure-commonmark/unnamed-chunk-70-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-71-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_files/figure-commonmark/unnamed-chunk-72-1.png)

``` r
txt <- readLines(aln_file[1])
```

    Warning in readLines(aln_file[1]): incomplete final line found on
    'FindAGene_CRY1_d3ff1/FindAGene_CRY1_d3ff1.a3m'

``` r
txt <- ifelse(startsWith(txt, ">"), txt, gsub("[a-z]", "", txt))
writeLines(txt, "msa_clean.fasta")

aln2 <- read.fasta("msa_clean.fasta")
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln2$ali)        # columns should now be 217
```

    [1] 8545  217

``` r
sim2 <- conserv(aln2)
plotb3(sim2[1:217], ylab = "Conservation Score")
```

![](Class11_files/figure-commonmark/unnamed-chunk-73-1.png)

``` r
sel <- which(sim2[1:217] >= 0.5)
length(sel)
```

    [1] 16

``` r
paste(sel, collapse = ",")
```

    [1] "8,9,10,13,14,17,21,24,35,38,54,59,62,66,73,78"
