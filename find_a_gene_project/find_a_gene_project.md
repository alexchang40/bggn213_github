# Find A Gene Project
Alex Chang

# 

> Q1. What is the name of the protein you are interested in?

I do not have a specific protein I am interested in, so I will use human
RBP4. Accession number NM_006744.4.

> Q2.

I performed a BLAST search against the nr/nt database, limiting the
organisms to bats, excluding models (XM/XP), and optimizing for highly
similar sequences. I copied the portions of the DNA sequence
demonstrating alignment and moved forward with it for the remaining
questions.

![Blast results: Q2](q2blast.png)

> Q3.

Fasta: \>RBP4_novel_miniopterus_schreibersii
MAKKDPEGLFLQDNIIAEFSVDENGQMSATAKGRVRLLNFCSNWDVCADMVGTFTDTEDPAKFKMKYWGVASFLQKG

The protein will be referred to as MS RBP4 novel for the rest of this
report. It is derived from the bat species M. schreibersii.

> Q4.

I performed a pBLAST search against the nr database to demonstrate that
the protein is novel. No protein demonstrates a 100% amino acid identity
match.

![Blast results: Q4](q4blast.png)

> Q5.

I picked some of the homologs from the prior pBLAST search and
established a FASTA file, and ran multiple sequence alignment using
CLUSTALW.

![Clustal results:](q5clustal.png)

> Q6. I used MEGA to create a phylogenetic tree of the previously
> referenced aligned file.

![Phylogenetic Tree of Retinol Binding Protein from Different
Species](q6tree.png)

> Q7.

Load Bio3d

``` r
library(bio3d)
```

Read the aligned FASTA sequence

``` r
aln <- read.fasta("aligned_seq.fasta")
```

Generate the pairwise percent identity matrix and subsequent heatmap

``` r
id <- seqidentity(aln)
heatmap(id)
```

![](find_a_gene_project_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q8.

Consensus sequence has a lot of gaps, so I will use the original novel
gene sequence.

![](Q8.png)

> Q9.

Generated a PDB of MS RBP4 novel using AlphaFold notebook. Resulting PDB
visualized using Mol \* viewer online.

![AlphaFold2 Theoretical Structure](q9alphafold.png)

> Q10.

Performed “Target” search of ChEMBEL for MS RBP4 novel. ChEMBL reports
29 binding assays and 3 functional assays, as well as 1275 points of
ligand efficiency data.

https://www.ebi.ac.uk/chembl/explore/target/CHEMBL3100

Looking into the binding assays yielded a manuscript in which the
resaerchers tested Fenretinide derivatives that “Act as Disrupters of
Interactions of Serum Retinol Binding Protein”

José Angel Campos-Sandoval, Clara Redondo, Gemma K. Kinsella, Akos Pal,
Geraint Jones, Gwen S. Eyre, Simon C. Hirst, John B. C. Findlay;
Fenretinide Derivatives Act as Disrupters of Interactions of Serum
Retinol Binding Protein (sRBP) with Transthyretin and the sRBP Receptor.
J. Med. Chem. 14 July 2011; 54 (13): 4378–4387.
https://doi.org/10.1021/jm200256g
