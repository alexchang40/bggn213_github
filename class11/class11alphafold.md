# Class 11: AlphaFold structure prediction
Alex

## Background

We ran AlphaFold2 from
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb)

We will:

1.  Read all model AF2 files
2.  Calculate RMSD between all models
3.  Calculate RMSF between all residues of all models
4.  Examine AF2 scores pLDDT and PAE
5.  Calculate residue conservation scores for all residues

## HIV-Pr Monomer

We get a zip archive file from colabfold that I have moved and unziped
into my project directory

### 1. Read all AF2 models

``` r
model_dir <- "hivpr_monomer_94b5b/"
```

``` r
pdb_files <- list.files(model_dir, pattern=".pdb", full.names = TRUE)
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=T, exefile="msa")
```

    Reading PDB files:
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### 2. RMSD

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 99 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m", 1:5)
rownames(rd) <- paste0("m", 1:5)

pheatmap(rd)
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-5-1.png)

### 3. RMSF per residue

``` r
rf <- rmsf(pdbs$xyz)

plot(rf, type = "h")
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-6-1.png)

### 4.

``` r
plot(pdbs$b[1,], type = "l")
points(pdbs$b[2,], type = "l", col="red")
points(pdbs$b[3,], type = "l", col="blue")
points(pdbs$b[4,], type = "l", col="green")
points(pdbs$b[5,], type = "l", col="purple")
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-7-1.png)

### 5. Residue conservation

``` r
aln_file <- list.files(model_dir, pattern=".a3m", full.names = TRUE)
aln <- read.fasta(aln_file, to.upper = T)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
consensus(aln, cutoff = 0.9)$seq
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
#library(bio3dview)

#view.pdbs(pdbs)
```

``` r
model_dir <- "hivpr_dimer_23119/"
```

``` r
pdb_files <- list.files(model_dir, pattern=".pdb", full.names = TRUE)
```

``` r
pdbs <- pdbaln(pdb_files, fit=T, exefile="msa")
```

    Reading PDB files:
    hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: hivpr_dimer_23119//hivpr_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 198 non NA positions

``` r
colnames(rd) <- paste0("m", 1:5)
rownames(rd) <- paste0("m", 1:5)

pheatmap(rd)
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
rf <- rmsf(pdbs$xyz)

plot(rf, type = "h")
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
plot(pdbs$b[1,], type = "l")
points(pdbs$b[2,], type = "l", col="red")
points(pdbs$b[3,], type = "l", col="blue")
points(pdbs$b[4,], type = "l", col="green")
points(pdbs$b[5,], type = "l", col="purple")
```

![](class11alphafold_files/figure-commonmark/unnamed-chunk-19-1.png)
