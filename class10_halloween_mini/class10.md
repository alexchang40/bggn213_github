# Class 10
Alex Chang

## Background: The Five Thirty Eight Candy Dataset

## Importing Dataset:

``` r
url <- "https://raw.githubusercontent.com/fivethirtyeight/data/master/candy-power-ranking/candy-data.csv"

candy = read.csv(url, row.names = 1)
head(candy)
```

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

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s `winpercent` value?

My favorite candy besides Twix is “Nestle Crunch”!

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy %>%
  filter(row.names(candy)=="Nestle Crunch") %>%
  select(winpercent)
```

                  winpercent
    Nestle Crunch   66.47068

> Q4. What is the `winpercent` value for “Kit Kat”?

``` r
candy %>%
  filter(row.names(candy)=="Kit Kat") %>%
  select(winpercent)
```

            winpercent
    Kit Kat    76.7686

> Q5. What is the `winpercent` value for “Tootsie Roll Snack Bars”?

``` r
candy %>%
  filter(row.names(candy)=="Tootsie Roll Snack Bars") %>%
  select(winpercent)
```

                            winpercent
    Tootsie Roll Snack Bars    49.6535

``` r
library(skimr)
skim(candy)
```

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

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

The winpercent variable looks to be on a different scale from the other
columns.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

0 represents a candy without chocolate, and 1 represents a candy with
chocolate.

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](class10_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
library(ggplot2)

ggplot(candy)+
  aes(winpercent)+
  geom_histogram(binwidth = 10)
```

![](class10_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

No.

> Q10. Is the center of the distribution above or below 50%?

``` r
median(candy$winpercent)
```

    [1] 47.82975

The center of the distribution is below 50%

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
choco <- candy$winpercent[as.logical(candy$chocolate)]
fruity <- candy$winpercent[as.logical(candy$fruity)]

mean(choco)
```

    [1] 60.92153

``` r
mean(fruity)
```

    [1] 44.11974

Chocolate seems to be preferred on average

> Q12. Is this difference statistically significant?

``` r
t.test(choco, fruity)
```

        Welch Two Sample t-test

    data:  choco and fruity
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

The difference is statistically significant with a p-value of 2.871e-08

## Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

``` r
candy %>%
  arrange(winpercent)%>%
  head(5)
```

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

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
candy %>%
  arrange(desc(winpercent))%>%
  head(5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> Q15. Make a first barplot of candy ranking based on `winpercent`
> values.

``` r
ggplot(candy)+
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q16. This is quite ugly, use the `reorder()` function to get the bars
> sorted by `winpercent`?

``` r
ggplot(candy)+
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-16-1.png)

Adding some color:

``` r
my_cols = rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "gold"
```

``` r
ggplot(candy)+
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill = my_cols) +
  ylab("")
```

![](class10_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
ggsave(filename="barplot.png", height = 40, width = 30, units ="cm")
```

![](barplot.png)

> Q17. What is the worst ranked chocolate candy?

Sixlets

> Q18. What is the best ranked fruity candy?

Starburst

## Taking a look at pricepercent

``` r
library(ggrepel)
```

What about value for money? Lets look at `pricepercent` to determine

``` r
ggplot(candy) +
  aes(winpercent, pricepercent, label = rownames(candy)) +
  geom_point(col =my_cols) +
  geom_text_repel(col=my_cols, size = 3.3, max.overlaps = 5)
```

![](class10_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q19. Which candy type is the highest ranked in terms of `winpercent`
> for the least money - i.e. offers the most bang for your buck?

Reese’s Miniatures seems to be the highest ranked for least money.

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
candy %>%
  arrange(desc(pricepercent))%>%
  select(pricepercent, winpercent)%>%
  head(5)
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

> Q21. Make a barplot again with geom_col() this time using pricepercent
> and then improve this step by step, first ordering the x-axis by value
> and finally making a so called “dot chat” or “lollipop” chart by
> swapping geom_col() for geom_point() + geom_segment().

``` r
ggplot(candy)+
  aes(pricepercent, reorder(rownames(candy),pricepercent)) +
  geom_segment(aes(yend = reorder(rownames(candy), pricepercent),
                   xend = 0), col = "gray40") +
  geom_point()
```

![](class10_files/figure-commonmark/unnamed-chunk-23-1.png)

## Exploring the correlation structure

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](class10_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Chocolate and fruity

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale = TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
ggplot(pca$x) +
  aes(PC1, PC2, label = row.names(candy))+
  geom_point(col = my_cols)+
  geom_text_repel(col = my_cols)
```

![](class10_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
my_data <- cbind(candy, pca$x)
```

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legible labels along with a plot title and
> subtitle:

``` r
p <- ggplot(my_data) +
  aes(x = PC1, y = PC2,
      size = winpercent/100,
      text = rownames(my_data), 
      label = rownames(my_data))+
  geom_point(col = my_cols)

p + geom_text_repel(size = 3.3, col = my_cols, max.overlaps = 7) +
  theme(legend.position = "none")+
  labs(title = "Halloween Candy PCA Space Map",
       subtitle = "Colored by type: chocolate bar (dark brown), chocholate other (light brown), fruity (gold), other (black)")
```

![](class10_files/figure-commonmark/unnamed-chunk-28-1.png)

Q25. Complete the code to generate the loadings plot above. What
original variables are picked up strongly by PC1 in the positive
direction? Do these make sense to you? Where did you see this
relationship highlighted previously?

``` r
ggplot(pca$rotation) +
  aes(PC1, 
      reorder(row.names(pca$rotation), PC1),
      fill = PC1) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-29-1.png)

Fruity, pluribus, and hard are strongly picked up by PC1 in the positive
direction.

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

Chocolate and bar seem to make a winning combination.

## PCA from Scratch on a mystery dataset

``` r
# Read a mystery 3D dataset - what could it be?
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](class10_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

Unsure at this point. Let’s perform PCA step by step

``` r
# Step 1: Compute the covariance matrix
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

83.49% of the total variance is captured by the first two principal
components together. This is more than the typical 70% needed to obtain
meaningful representation

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(-scores) +
  aes(PC1, PC2) +
  geom_point()
```

![](class10_files/figure-commonmark/unnamed-chunk-35-1.png)

Verifying the “by-hand” calculation against `prcomp()`:

``` r
# Verify with prcomp() - note no scaling needed here
p2 <- prcomp(m)
summary(p2)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p2$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](class10_files/figure-commonmark/unnamed-chunk-37-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

The results from `prcomp()` did not match the manual eigen
decomposition, likely because the two methods weighted direction
differently, resulting in the proportions being flipped between the two.
This is fixed by manually applying a negative to scores in the
“incorrectly” weighted method.

## Optional extension questions

``` r
losers = candy[which(candy$winpercent < 50),]
winners = candy[which(candy$winpercent >= 50),]
```

> Q31. Are popular candies more expensive? In other words: is price
> significantly different between “winners” and “losers”? List both
> average values and a P-value along with your answer.

``` r
mean(losers$pricepercent)
```

    [1] 0.3743696

``` r
mean(winners$pricepercent)
```

    [1] 0.580359

``` r
t.test(losers$pricepercent, winners$pricepercent)
```

        Welch Two Sample t-test

    data:  losers$pricepercent and winners$pricepercent
    t = -3.5653, df = 82.798, p-value = 0.0006068
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     -0.32090727 -0.09107157
    sample estimates:
    mean of x mean of y 
    0.3743696 0.5803590 

It appears that the popular candies to tend to be more expensive, as the
average price_percent for the less popular is 0.3744, for more popular
is 0.5804, and the p-value is 0.0006068.

> Q32. Are candies with more sugar more likely to be popular? What is
> your interpretation of the means and P-value in this case?

``` r
mean(losers$sugarpercent)
```

    [1] 0.4314565

``` r
mean(winners$sugarpercent)
```

    [1] 0.5343077

``` r
t.test(losers$sugarpercent, winners$sugarpercent)
```

        Welch Two Sample t-test

    data:  losers$sugarpercent and winners$sugarpercent
    t = -1.6958, df = 81.799, p-value = 0.09373
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     -0.22350935  0.01780701
    sample estimates:
    mean of x mean of y 
    0.4314565 0.5343077 

In this case, candies with more sugar are not more likely to be popular,
as the means are close together (around 0.50) and the p-value is greater
than the typical cutoff of 0.05 (and more stringent 0.01).
