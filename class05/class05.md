# Class 05: Data Viz with ggplot
Alex Chang

- [Background](#background)
  - [Comparing base graphics with
    ggplot2](#comparing-base-graphics-with-ggplot2)
- [Gene Expression Plot](#gene-expression-plot)
- [GapMinder data](#gapminder-data)
- [Plotting GDP vs Life Expectancy](#plotting-gdp-vs-life-expectancy)

## Background

Today we are going to learn all about the **ggplot2** pakcage in R.

There are tones of graphics packages in R (like the `plot()` function we
used last day) and add on packages like **ggplot2**.

### Comparing base graphics with ggplot2

We can use the in-build data frame `cars` to play with plotting:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

``` r
plot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with ggplot: First install with \`install.packages()’

> I do not want to run `install.packages("ggplot")` in my quarto
> document as it is re-installed every time the report is rendered

Every time I want to use functions from given packages, I need to load
the package with a `library()` call:

``` r
library(ggplot2)
ggplot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 things:

- the **data** (data.frame we want to plot from)
- the **aesthetics** (how the columns of the data map to the plot)
- the **geom** (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(data = cars) +
    aes(x = speed, y = dist) + 
    geom_point() +
  geom_smooth(method="lm") +
  theme_bw() +
  labs(x = "Speed (MPH)",
       y="Stopping Distance(Ft)",
       title="Stopping Distances")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Gene Expression Plot

Read the data from online:

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

plot:

``` r
p <- ggplot(genes) +
  aes(x=Condition1, y=Condition2, col = State) +
  geom_point() +
  scale_color_manual(values = c("blue", "grey", "red")) + 
  labs(x = "Control",
       y="Treatment",
       title="Gene Expression Changes Upon Drug Treatment",
       subtitle = "GLP-1 inhibitors from Novo") +
  theme_bw()
p
```

![](class05_files/figure-commonmark/unnamed-chunk-6-1.png)

We can install extra packages with `install.packages()` like theme
packages (for fun) or actually useful ones like **patchwork** for
combining plots

``` r
library(patchwork)

# Setup some example plots 
p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))

# Use patchwork to combine them here:
(p1 | p2 | p3) /
      p4
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
p1/p2/(p3|p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
p +
  facet_wrap(~State)
```

![](class05_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. How many genes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

> Q. How many are “up” regulated

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

``` r
sum(genes$State == "up")
```

    [1] 127

> Q. What percentage of genes are “down” regulated?

``` r
total_genes <- nrow(genes)
total_down <- sum(genes$State == "down")
ans <- round(total_down/total_genes * 100, digits = 2)
ans
```

    [1] 1.39

The percentage of down-regulated genes is 1.39%.

## GapMinder data

Famous gapminder dataset

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
```

> Q. How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. How many countries are in this dataset?

``` r
length(unique(gapminder$country))
```

    [1] 142

``` r
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

## Plotting GDP vs Life Expectancy

``` r
continent_plot <- ggplot(gapminder) +
  aes(x=gdpPercap, y=lifeExp, color = continent) +
  geom_point(alpha = 0.2)
continent_plot
```

![](class05_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
continent_plot + facet_wrap(~continent)
```

![](class05_files/figure-commonmark/unnamed-chunk-18-1.png)

Histograms of gapminder:

``` r
ggplot(gapminder) +
  aes(lifeExp, fill = continent)+
  geom_histogram() +
  facet_wrap(~continent)
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class05_files/figure-commonmark/unnamed-chunk-19-1.png)

and a boxplot:

``` r
ggplot(gapminder) +
  aes(lifeExp, y = continent, fill = continent)+
  geom_boxplot()
```

![](class05_files/figure-commonmark/unnamed-chunk-20-1.png)
