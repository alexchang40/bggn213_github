# Class 07: Machine Learning 1
Alex Chang

## Background

Today, we explored some unsupervised ML methods that are very popular in
bioinformatics, including clustering and dimensionality reduction
methods.

## K-means clustering

kmeans clustering is the most widely used method of clustering: k stands
for the number of groups (clusters) that the user wants to define

The main function in “base R” is `kmeans()`.

Before going too deep let’s make up some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1] -1.4057153 -0.6190109  0.1474720  0.5365377 -0.6635013  1.4742164
     [7]  1.2287648 -1.1544310 -1.7003274  0.3800256

``` r
hist(rnorm(10000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3:

``` r
x <- c(rnorm(30, mean =3),
       rnorm(30, mean = -3))
z <- cbind(x = x, y = rev(x))
z
```

                   x          y
     [1,]  2.2306307 -3.8467308
     [2,]  4.3812004 -0.7662819
     [3,]  3.2654370 -2.8222094
     [4,]  3.0382840 -2.2544247
     [5,]  3.5433416 -0.9650036
     [6,]  4.1493850 -3.1303828
     [7,]  1.1243437 -2.4585022
     [8,]  2.8557966 -2.4064216
     [9,]  1.6132979 -1.9066151
    [10,]  0.9202920 -2.5905712
    [11,]  4.7994269 -4.4072497
    [12,]  2.4553069 -2.2408886
    [13,]  1.6726694 -2.5427602
    [14,]  3.3911208 -2.7047850
    [15,]  4.9821984 -3.3497286
    [16,]  2.1116828 -2.4499248
    [17,]  3.0892907 -2.0621548
    [18,]  3.2137392 -3.6378312
    [19,]  2.7683785 -4.6091434
    [20,]  2.6075892 -3.1807378
    [21,]  3.8626799 -3.2122204
    [22,]  2.4125383 -0.8840073
    [23,]  4.2279477 -3.4938623
    [24,]  1.9075423 -2.6055183
    [25,]  2.5819148 -2.3780888
    [26,]  2.2401889 -3.2130891
    [27,]  2.4899014 -4.1916284
    [28,]  3.0161649 -2.2603296
    [29,]  0.8122318 -3.0763033
    [30,]  3.0120764 -0.8607991
    [31,] -0.8607991  3.0120764
    [32,] -3.0763033  0.8122318
    [33,] -2.2603296  3.0161649
    [34,] -4.1916284  2.4899014
    [35,] -3.2130891  2.2401889
    [36,] -2.3780888  2.5819148
    [37,] -2.6055183  1.9075423
    [38,] -3.4938623  4.2279477
    [39,] -0.8840073  2.4125383
    [40,] -3.2122204  3.8626799
    [41,] -3.1807378  2.6075892
    [42,] -4.6091434  2.7683785
    [43,] -3.6378312  3.2137392
    [44,] -2.0621548  3.0892907
    [45,] -2.4499248  2.1116828
    [46,] -3.3497286  4.9821984
    [47,] -2.7047850  3.3911208
    [48,] -2.5427602  1.6726694
    [49,] -2.2408886  2.4553069
    [50,] -4.4072497  4.7994269
    [51,] -2.5905712  0.9202920
    [52,] -1.9066151  1.6132979
    [53,] -2.4064216  2.8557966
    [54,] -2.4585022  1.1243437
    [55,] -3.1303828  4.1493850
    [56,] -0.9650036  3.5433416
    [57,] -2.2544247  3.0382840
    [58,] -2.8222094  3.2654370
    [59,] -0.7662819  4.3812004
    [60,] -3.8467308  2.2306307

``` r
plot(z)
```

![](class07_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.683606  2.825887
    2  2.825887 -2.683606

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 61.63107 61.63107
     (between_SS / total_SS =  88.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector” aka “membership vector” or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster centers in a different
> color.

``` r
plot(z, col = k$cluster)
points(k$centers, col = "magenta", pch = 16)
```

![](class07_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run K-means again and cluster into 4 grps and show the results
> figure as above

``` r
k2 <-kmeans(z, 4)
k2
```

    K-means clustering with 4 clusters of sizes 30, 8, 12, 10

    Cluster means:
              x         y
    1 -2.683606  2.825887
    2  3.811707 -3.754006
    3  3.086873 -1.883783
    4  1.724047 -2.787075

    Clustering vector:
     [1] 4 3 3 3 3 2 4 3 4 4 2 3 4 3 2 4 3 2 2 4 2 3 2 4 3 4 2 3 4 3 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 61.631071  8.105342  9.832735  6.010675
     (between_SS / total_SS =  91.7 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col = k2$cluster)
points(k2$centers, col = "magenta", pch = 16)
```

![](class07_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL
for(i in 1:10) {
  k <- kmeans(z, centers = i)
  ans <- c(ans, k$tot.withinss)
}
```

``` r
ans
```

     [1] 1033.89756  123.26214  102.03797   85.37777   64.30213   53.83908
     [7]   69.75838   33.58499   32.13974   25.07469

``` r
plot(ans, type = "o")
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering directly;
rather youmust provide it with a “distance/dissimilarity matrix”

``` r
d <- dist(z)
hc <- hclust(d)
```

``` r
plot(hc)
abline(h=8, col = "red")
```

![](class07_files/figure-commonmark/unnamed-chunk-14-1.png)

We can “cut” our tree/dendrogram at a given height to yield groupings
(clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h = 8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k = 2` instead of a give `h=` height
value.

``` r
grps <- cutree(hc, k = 2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our HIerarchical
> Clustering results:

``` r
plot(z, col = grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-17-1.png)

## Principal Component Analysis

Here we play with some data on the unhealthy eating habits of folks from
the UK. The data have maximum variance along PC1, then PC2, etc

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-19-1.png)

A plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

**pheatmap** is a package that allows us to create a heatmap; we can
install with `install.packages("pheatmap")`

``` r
library(pheatmap)

pheatmap(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

## PCA is efficient for identifying relationships

The main function in “base R” for PCA is calle `prcomp()`

For this function, we will want to take the transpose of our data so we
analyze the foods

``` r
pca <- prcomp ( t(x))
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure (also called other things in
different settings)

``` r
country_colors <- c("orange", "red", "blue", "darkgreen")

ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col = country_colors) +
  geom_text(aes(label = row.names(pca$x)), 
            col = country_colors,
            vjust = -0.5) +
  labs(title = "PC plot of United Kingdom Food Choices") +
  theme_grey()
```

![](class07_files/figure-commonmark/unnamed-chunk-25-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col() +
  labs(title = "PC1 Plot of Individual Foods") +
  ylab("Food Type") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)
