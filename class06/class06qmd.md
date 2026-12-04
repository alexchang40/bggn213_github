# Class 06: R functions
Alex Chang

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use to call the function)
- input *arguments* (one or more, comma-separated inputs)
- a *body* (lines of R code that perform the function)
- the *return value* (not always necessary, specifies what the function
  spits back out)

## First function

Let’s write a function to add numbers together

``` r
add <- function(x, y=0) {
  x + y
}
```

Testing it out

``` r
add(1, 100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. *Required* means
there is a default value to fall back on if an input is not provided
(like the `y` input above)

What if I wanted to run `add()` on 3 inputs?

``` r
add <- function(x, y=0, z =0) {
  x + y + z
}
```

``` r
add(1, 100, 10)
```

    [1] 111

**Side note:** R has the ability to take any number of inputs -\> you
don’t have to spell every input arg out like `x`, `y`, and `z` via `...`
called “ellipses” input argument

## DNA sequence generator

Write a function to generate random nucleotide sequences, where the user
can specify length.

A useful function to get us started here is the base R `sample()`
function

``` r
sample(x=1:10, size=6)
```

    [1]  6  3  4 10  7  2

Let’s make a random di-nucleotide sequence

``` r
nucleotides <- c("A", "T", "C", "G")

sample(nucleotides, size=5, replace=T)
```

    [1] "T" "A" "C" "C" "G"

This is out working code “snipet” that does what we want -\> let’s make
it a function

``` r
generate_seq <- function(seq_length=25) {
  sample(nucleotides, size=seq_length, replace = T)
}
```

``` r
temp <- generate_seq()
generate_seq(10)
```

     [1] "G" "C" "T" "C" "T" "A" "A" "T" "G" "A"

### Optional FASTA format

Currently the function returns: “T” “T” “T” “A” “A” “G” “A” “C” “C” “A”
“A” i.e multi-element character vectors

We may want it to look like “TTTAAGACCAA”, likely more useful.

A base R function that might help us here is `paste()`

``` r
paste(temp, collapse = "")
```

    [1] "GCCATGATTGATCGGGCATGGGACA"

``` r
#initialize function:
#seq_length: the length of the generated sequence
#fasta: whether the generated sequence will be in fasta format or not
generate_DNA <- function(seq_length=25, fasta = T) {
  n <- sample(nucleotides, size=seq_length, replace = T)
  
  if(fasta) {
    id <- paste(">len", seq_length, sep = "")
    temp <- paste(n, collapse = "")
    return(cat(id, temp, sep = "\n"))
  }
  else if(fasta == F) {
    return(n)
  }
}
```

``` r
generate_DNA(15, fasta = F)
```

     [1] "C" "G" "A" "G" "G" "A" "A" "C" "G" "T" "G" "T" "C" "A" "A"

\##Protein sequence generation function

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format

``` r
proteins <- c("A", "C", "D", "E", "F", "G", "H", "I", "K", "L", "M", "N", "P", "Q", "R", "S", "T", "V", "W", "Y")

#initialize function:
#seq_length: the length of the generated sequence
#fasta: whether the generated sequence will be in fasta format or not
generate_protein <- function(seq_length=25, fasta = T) {
  n <- sample(proteins, size=seq_length, replace = T)
  
  if(fasta) {
    id <- paste(">len", seq_length, sep = "")
    temp <- paste(n, collapse = "")
    return(cat(id, temp, sep = "\n"))
  } else {
    return(n)
  }
}
```

> Q. Use our new `generate_protein()` function to make a series of
> random protein sequences ranging from 6 to 13 amino acids in length

``` r
lengths <- 6:13
for(i in lengths) {
  generate_protein(i)
}
```

    >len6
    EIWDAC
    >len7
    KDLRAMQ
    >len8
    CPMEKHWP
    >len9
    QQYYTIRWW
    >len10
    HIQSFGTCRN
    >len11
    EKDKSASGIGW
    >len12
    SKTCYYDQAYDS
    >len13
    AFFLFTIDSPQFM

Another very R specific way to do this is with the `sapply()` function

``` r
#?sapply()
```

``` r
sapply(6:13, generate_protein, fasta=T)
```

    >len6
    GNEASW
    >len7
    NKHYDHH
    >len8
    WKLRNWVT
    >len9
    IAVDDEGVM
    >len10
    HEEIGDLCRC
    >len11
    QPMYTGWDEFW
    >len12
    QQLCTTWDRPWD
    >len13
    PAGYGIGASVCYF

    [[1]]
    NULL

    [[2]]
    NULL

    [[3]]
    NULL

    [[4]]
    NULL

    [[5]]
    NULL

    [[6]]
    NULL

    [[7]]
    NULL

    [[8]]
    NULL

> Q. Are these sequences unique in Nature. To test this we will BLASTp
> all of them against the NR database

| Length | %Cov | %Ide  | Unique |
|--------|------|-------|--------|
| 6      | 100  | 100   | no     |
| 7      | 100  | 100   | no     |
| 8      | 100  | 87.5  | no     |
| 9      | 100  | 88.89 | no     |
| 10     | 90   | 88.88 | no     |
| 11     | 82   | 88.89 | no     |
| 12     | 83   | 90.00 | no     |
| 13     | 100  | 62.50 | yes    |
