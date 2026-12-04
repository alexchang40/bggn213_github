# Class 19: Pertussis
Alex Chang

# Background:

Pertussis (better known as whooping cough) is highly contagious, and has
a trepidatious history in the United States. Around the 1960s, an
effective vaccine was developed based on the whole cell, but anti-vax
sentiment (which has repeated itself multiple times under different
circumstances!) caused the decline of many of the vaccine manufacturing
companies. As outbreaks inevitably resumed, a less reactive but also
less effective vaccine was developed known as aP; however the CDC is
still concerned about outbreaks.

> Q1. Using either the file `pertussis.csv`, assign the CDc pertussis
> case number data to a data frame called cdc and use ggplot to make a
> plot of cases numbers over time.

``` r
library(readr)
cdc <- read_csv("pertussis.csv")
head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

``` r
library(ggplot2)
p <- ggplot(cdc)+
  aes(Year, Cases) +
  geom_point()+
  geom_line()+
  geom_vline(xintercept = 1947, col = "blue")+
  labs(title = "Pertussis Cases by Year (1922-2025", x = "Year", y = "Number of cases") +
  scale_y_continuous(labels = scales::label_comma())
p
```

![](class19_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q2. Add lines to our previous plot for the 1982

``` r
p +
  geom_vline(xintercept = 1998, color = "purple", linetype = "dashed") +
  geom_vline(xintercept = 1992, color = "red", linetype = "dashed") +
  geom_vline(xintercept = 2024, col = "green", linetype = "dashed") +
  geom_vline(xintercept = 2005, color = "red", linetype = "dashed")
```

![](class19_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q3. Describe what happened after the introduction of the aP vaccine.

After the introduction of the aP vaccine, there was a small spike in
cases 13 years later, which likely points to the vaccine efficacy waning
over time.

As said by Barry during lecture, this same pattern was observed in
multiple countries: a small spike was seen 13 years after the initial
introduction of the aP vaccine.

Other hypotheses include: 1. More sensitive PCR-based testing 2. Vaccine
hestiancy 3. Bacterial evolution

<u>Why does aP induced protection wane faster than wP induced
protection. What is missing and how can we add it back?</u>

## CMI-PB

The CMI-PB project aims to help answer this big question by making data
about the immune response to Pertussis booster (PB) booster shots
available.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

``` r
library(jsonlite)
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
```

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many male and female patients?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

\##Side-note: working with dates

``` r
library(lubridate)
today()
```

    [1] "2026-12-04"

``` r
today() - mdy("02-17-1998")
```

    Time difference of 10517 days

``` r
time_length( today() - ymd("1998-02-17"),  "years")
```

    [1] 28.79398

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE) 
titer <- read_json("http://cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
```

To make sense of all this data and be able to ask questions that use
data from multiple database tables I need to “merge” or “join” the
`subject` and `specimen` tables together.

``` r
library(dplyr)

meta <- inner_join(subject, specimen)
dim(meta)
```

    [1] 1503   13

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(meta, titer)
dim(abdata)
```

    [1] 61956    20

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset specimen_id
    1    1986-01-01    2016-09-12 2020_dataset           1
    2    1986-01-01    2016-09-12 2020_dataset           1
    3    1986-01-01    2016-09-12 2020_dataset           1
    4    1986-01-01    2016-09-12 2020_dataset           1
    5    1986-01-01    2016-09-12 2020_dataset           1
    6    1986-01-01    2016-09-12 2020_dataset           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q. How many different antigens?

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q. Make a quick boxplot of MFI_normalized vs antigen

``` r
ggplot(abdata) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-17-1.png)

## Focus on IgG only

``` r
igg <- abdata |>
  filter(isotype == "IgG")
```

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-19-1.png)

> Q. Is there any obvious difference between aP and wP folks?

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col = infancy_vac) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-20-1.png)

There is no clear difference at this level of detail for aP and wP. What
about over time - we can facet by `visit`:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col = infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow = 2) +
  xlim(c(0, 45))
```

![](class19_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q15. Filter to pull out a few specific antigens for analysis and
> create a boxplot for each.

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "PT", "FHA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x=MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  geom_boxplot(show.legend = TRUE) +
  facet_wrap(vars(visit), nrow=2) +
  xlim(c(0, 45))+
  theme_bw()
```

![](class19_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

> Q17. Do you see any clear difference between aP and wP responses?

> Q Add a trendline with `geom_smooth()`

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line(alpha = 0.4) +
    geom_smooth(aes(group = infancy_vac),
                method = NULL,
                se = FALSE,
                span = 0.3) +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="CMI-PB 2021 dataset IgG PT",
       subtitle = "Dashed lines at day 0 (pre-boost) and 14 (post boost)")
```

![](class19_files/figure-commonmark/unnamed-chunk-23-1.png)
