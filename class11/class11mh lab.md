# class 11: Alpha Fold structural prediction
Maryam Howayer

- [Background](#background)
- [HIV-pr Monomer](#hiv-pr-monomer)
- [Read All Model AF2 files](#read-all-model-af2-files)
  - [RmsD](#rmsd)
  - [RMSF per resdiue](#rmsf-per-resdiue)
- [5. Score Residue Conservation](#5-score-residue-conservation)

## Background

We ran Alpha Fold2 from the
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb#scrollTo=kOblAo-xetgx)

We will: 1. Read all model AF2 files 2.Calculate the RMSD between all
models 3. calculate RMSF between all residues of all models 4. Examine
AF2 scores PLDDT and PAE 5. Calculate residue conservation scores for
all residues

## HIV-pr Monomer

we get a zip archive file from the colabfold that I have moved and
unziped in my project directory

## Read All Model AF2 files

``` r
model_dir <- "hipr_monomer_94b5b/"
```

``` r
pdb_files <- list.files(model_dir, pattern=".pdb", full.names =T)
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=T, exefile="msa")
```

    Reading PDB files:
    hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: hipr_monomer_94b5b//hipr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RmsD

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 99 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)

pheatmap(rd)
```

![](class11mh-lab_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF per resdiue

``` r
rf <- rmsf(pdbs$xyz)

plot(rf, type="h")
```

![](class11mh-lab_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
plot(pdbs$b[1,], typ="l")
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="magenta")
points(pdbs$b[5,], typ="l", col="purple")
```

![](class11mh-lab_files/figure-commonmark/unnamed-chunk-7-1.png)

## 5. Score Residue Conservation

``` r
aln_file <- list.files(model_dir, pattern="a3m", full.names=T)

aln <- read.fasta(aln_file, to.upper= T)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](class11mh-lab_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
consensus(aln, cutoff= 0.9)$seq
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
##library(bio3dview)

##view.pdbs(pdbs)
```
