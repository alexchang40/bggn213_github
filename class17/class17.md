# Class 17: Sequencing
Alex Chang
2026-11-30

# Section 1. Proportion of G/G in a population

Downloaded a CSV file from Ensembl \<
<https://www.ensembl.org/Homo_sapiens/Variation/Summary?v=rs8067378>

We read the CSV file

``` r
mxl <- read.csv("373531-SampleGenotypes-Homo_sapiens_Variation_Sample_rs8067378.csv")
head(mxl)
```

      Sample..Male.Female.Unknown. Genotype..forward.strand. Population.s. Father
    1                  NA19648 (F)                       A|A ALL, AMR, MXL      -
    2                  NA19649 (M)                       G|G ALL, AMR, MXL      -
    3                  NA19651 (F)                       A|A ALL, AMR, MXL      -
    4                  NA19652 (M)                       G|G ALL, AMR, MXL      -
    5                  NA19654 (F)                       G|G ALL, AMR, MXL      -
    6                  NA19655 (M)                       A|G ALL, AMR, MXL      -
      Mother
    1      -
    2      -
    3      -
    4      -
    5      -
    6      -

Determining the proportion homozygous for asthma (G\|G)

``` r
sum(mxl$Genotype..forward.strand.=="G|G")/nrow(mxl)
```

    [1] 0.140625

# Section 2. Initial RNA-Seq analysis

We begin by taking a quick look at some fastq files, running `head`,
`tail`, `less` in terminal.

# Section 3. Galaxy analysis

I ran a Galaxy pipeline on the gene expression data. We will download
the results of cufflinks on the datasets and determine which genes have
an FPKM score above 0.

``` r
gal <- read.table("Galaxy20-[Cufflinks on dataset 11 and 19_ gene expression].tabular", header = TRUE)
head(gal)
```

      tracking_id class_code nearest_ref_id gene_id gene_short_name
    1       SPNS3          -              -   SPNS3           SPNS3
    2      ANKFY1          -              -  ANKFY1          ANKFY1
    3      CYB5D2          -              -  CYB5D2          CYB5D2
    4      UBE2G1          -              -  UBE2G1          UBE2G1
    5       ZZEF1          -              -   ZZEF1           ZZEF1
    6      ATP2A3          -              -  ATP2A3          ATP2A3
                 tss_id                 locus length coverage FPKM FPKM_conf_lo
    1          TSS15197 chr17:4337218-4391499      -        -    0            0
    2          TSS19498 chr17:4066664-4167274      -        -    0            0
    3 TSS22080,TSS25677 chr17:4046461-4060995      -        -    0            0
    4          TSS13910 chr17:4172511-4269969      -        -    0            0
    5          TSS16006 chr17:3907738-4046253      -        -    0            0
    6          TSS27666 chr17:3827162-3867758      -        -    0            0
      FPKM_conf_hi FPKM_status
    1            0          OK
    2            0          OK
    3            0          OK
    4            0          OK
    5            0          OK
    6            0          OK

``` r
#determine which genes demonstrate FPKM > 0
which <- gal$FPKM>0
gal[which,1]
```

    [1] "ZPBP2"  "GSDMB"  "GSDMA"  "ORMDL3" "PSMD3" 

# Section 4. Boxplot analysis

We begin by reading a file depicting genetic differences on a much
larger, population-level scale.

``` r
pop <- read.table("rs8067378_ENSG00000172057.6.txt")
head(pop)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

> Q 13: Determine the sample size for each genotype and their
> corresponding median expression levels for each of the genotypes.

``` r
summary(pop)
```

           sample           geno          exp        
     Length   :462   Length   :462   Min.   : 6.675  
     N.unique :462   N.unique :  3   1st Qu.:20.004  
     N.blank  :  0   N.blank  :  0   Median :25.116  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.640  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.779  
                                     Max.   :51.518  

``` r
a.g <- pop[pop$geno == "A/G",]
a.a <- pop[pop$geno == "A/A",]
g.g <- pop[pop$geno == "G/G",]
```

For the A/G genotype:

``` r
#sample size:
nrow(a.g)
```

    [1] 233

``` r
#median expression level:
median(a.g$exp)
```

    [1] 25.06486

For the A/A genotype:

``` r
#sample size:
nrow(a.a)
```

    [1] 108

``` r
#median expression level:
median(a.a$exp)
```

    [1] 31.24847

For the G/G genotype:

``` r
#sample size:
nrow(g.g)
```

    [1] 121

``` r
#median expression level:
median(g.g$exp)
```

    [1] 20.07363

> Q 14. Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

Call ggplot2

``` r
library(ggplot2)
```

Boxplots:

``` r
ggplot(pop) +
  aes(geno, exp, fill = geno) +
  geom_boxplot() +
  geom_point(position = position_jitter(width = 0.2), alpha = 0.3, size = 1.5) +
  labs(x = "Genotype",
       y = "Expression") +
  theme(legend.position = "none")
```

![](class17_files/figure-commonmark/unnamed-chunk-11-1.png)

As shown by the boxplot, the relative expression of G/G and A/A do not
even share interquartile range, and the relative expression of the
heterozygote A/G is somewhere in the middle. We could infer that the A
allele increases gene expression, and thus the SNP does indeed effect
the expression of ORMDL3 based on this, although more statistical
analysis may be desired.
