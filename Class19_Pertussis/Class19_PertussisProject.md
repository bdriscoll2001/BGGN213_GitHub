# Class19: Investigating Pertussis Project
Bellana Driscoll: 200477752

## Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis. Though
all ages are affected, morbidity is highest amongst infants. Let’s look
at CDC data of Pertussis cases from archival records all the way back to
1922.

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line.

``` r
cdc <- read.csv("pertussis.csv", header = T)

head(cdc)
```

      Year   Cases    Status
    1 1922 107,473 Finalized
    2 1923 164,191 Finalized
    3 1924 165,418 Finalized
    4 1925 152,003 Finalized
    5 1926 202,210 Finalized
    6 1927 181,411 Finalized

``` r
library(ggplot2)

ggplot(cdc)+
  aes(Year, Cases)+
  geom_point()
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-2-1.png)

This looks bad because it thinks that the cases are characters

``` r
library(readr)
cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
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

baseplot <- ggplot(cdc)+
  aes(Year, Cases)+
  geom_point()+geom_line()+
  scale_y_continuous(labels = scales::label_comma())+
  geom_vline(xintercept = 1946, linetype = 2, col="Blue") 

baseplot
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant.

``` r
baseplot_lines <- baseplot + geom_vline(xintercept = 1992, linetype = 2, col="Red") + geom_vline(xintercept = 2005, linetype=2, col="darkgreen")+geom_vline(xintercept = 2001,linetype = 2, col="Purple")

baseplot_lines
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-5-1.png)

With labels

``` r
vlines <- data.frame(
  x     = c(1946, 1992, 2001, 2005),
  label = c("wP(1946)", "aP(1992)", "My birth", "aP Booster(2005)"),
  col= c("blue", "red", "purple", "darkgreen")
  )


baseplot_lines_labels <- baseplot_lines + ggrepel::geom_text_repel(data = vlines,
                  aes(x = x, y = Inf, label = label, color = col),
                  direction = "y",
                  hjust = 0, nudge_x = 0.5,
                  segment.color = NA,
                  inherit.aes = FALSE) +
                  scale_color_identity()

baseplot_lines_labels
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q3.

## CMI-PB

The CMI-PB project aims to help answer this big question by making data
about the immune reponse to Pertussis booster (PB) shots available.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

I can install this package with `install.packages("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = T)

head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Bonus Q. How many subjects are in this dataset?

``` r
nrow(subject)
```

    [1] 172

**BonusA. 172 subjects**

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

**A4. 87 aP infancy subjects and 85 wP infancy subjects**

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

**A5. 112 Female patients and 60 Male patients**

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)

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

**A6. Answer is the table printed out**

## Side-note: working with dates

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
today()
```

    [1] "2026-12-06"

How old am I?

``` r
today() - mdy("05-19-2001")
```

    Time difference of 9332 days

## Joining multiple tables

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = T)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of this data and be able to ask questions that use data
from multiple database tables I need to “merge” or “join” the `subject`
and `specimen` tables together.

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
meta <- inner_join(subject, specimen)
```

    Joining with `by = join_by(subject_id)`

``` r
head(meta)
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
    2    1986-01-01    2016-09-12 2020_dataset           2
    3    1986-01-01    2016-09-12 2020_dataset           3
    4    1986-01-01    2016-09-12 2020_dataset           4
    5    1986-01-01    2016-09-12 2020_dataset           5
    6    1986-01-01    2016-09-12 2020_dataset           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

Read in the plasma_ab_titer data

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = T)

head(titer)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

Join the titer data with the metadata

``` r
abdata <- inner_join(meta, titer)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    20

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

**A12. Answer in the table above**

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> BonusQ. Make a quick boxplot of MFI_normalized vs antigen

``` r
ggplot(abdata)+
  aes(MFI_normalised, antigen)+
  geom_boxplot()
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-20-1.png)

## Focus on IgG only

``` r
igg <- abdata |>
  filter(isotype == "IgG")
```

``` r
ggplot(igg)+
  aes(MFI_normalised, antigen)+
  geom_boxplot()
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-22-1.png)

> BonusQ. Is there any obvious difference between aP and wP subjects for
> antigen?

``` r
ggplot(igg)+
  aes(MFI_normalised, antigen, colour = infancy_vac)+
  geom_boxplot()
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units

``` r
ggplot(igg)+
  aes(MFI_normalised, antigen, colour = infancy_vac)+
  geom_boxplot()+
  xlim(c(0,45))+
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 17 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-24-1.png)

**A14. TT, OVA and DT don’t appear to change at all over time. PT, PRN,
FIM 2/3 and FHA all seem to change over time (increasing and then
decreasing)**

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("PT", "DT")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x=MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  geom_boxplot(show.legend = T) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw() + 
  xlim(c(0,30))
```

    Warning: Removed 3 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-25-1.png)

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
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-26-1.png)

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
    geom_line(alpha=0.4) +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
    geom_smooth(aes(group = infancy_vac), se = FALSE, span = 0.4, linewidth = 1) +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_PertussisProject_files/figure-commonmark/unnamed-chunk-27-1.png)
