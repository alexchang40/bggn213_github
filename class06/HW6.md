# HW 6
Alex Chang

``` r
# Can you improve this analysis code?
library(bio3d)
s1 <- read.pdb("4AKE") # kinase with drug
```

      Note: Accessing on-line PDB file

``` r
s2 <- read.pdb("1AKE") # kinase no drug
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
s3 <- read.pdb("1E4Y") # kinase with drug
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

![](HW6_files/figure-commonmark/unnamed-chunk-1-1.png)

``` r
plotb3(s2.b, sse=s2.chainA, typ="l", ylab="Bfactor")
```

![](HW6_files/figure-commonmark/unnamed-chunk-1-2.png)

``` r
plotb3(s3.b, sse=s3.chainA, typ="l", ylab="Bfactor")
```

![](HW6_files/figure-commonmark/unnamed-chunk-1-3.png)

> Q6. How would you generalize the original code above to work with any
> set of input protein structures?

``` r
#generate_protein_plot takes the input 4 sequence code for protein and outputs a plot.
generate_protein_plot <- function(input_seq) {
  library(bio3d) #ensure library is called
  s1 <- read.pdb(input_seq) #reads the input 4 sequence code
  s1.chainA <- trim.pdb(s1, chain="A", elety="CA")
  s1.b <- s1.chainA$atom$b

  plotb3(s1.b, sse=s1.chainA, typ="l", ylab="Bfactor")
}
```

``` r
generate_protein_plot("4AKE")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/27/fwbvq0nx6l1fp96pfsq33yrc0000gn/T//Rtmp0hTswd/4AKE.pdb exists.
    Skipping download

![](HW6_files/figure-commonmark/unnamed-chunk-3-1.png)
