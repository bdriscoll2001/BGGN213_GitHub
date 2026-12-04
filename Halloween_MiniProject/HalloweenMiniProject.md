# Halloween Mini Project
Bellana Driscoll

## Backgrounnd

It’s Halloween! Let’s dig into some candy-related data :)

## Data Import

538 make their “match-up” data available as a CSV file that we can read
in R:

``` r
candy_file <- "candy-data.csv"
candy = read.csv(candy_file, row.names = 1)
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

## Exploratory Analysis

> Q1. How many different types of candy are in this data set

``` r
nrow(candy)
```

    [1] 85

**A1. 85 different types of candy**

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

**A2: 38**

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
round(candy["Charleston Chew", ]$winpercent,2)
```

    [1] 38.98

**A3. 38.98 percent**

> Q4. What is the winpercent value for “Kit Kat”?

``` r
round(candy["Kit Kat", ]$winpercent, 2)
```

    [1] 76.77

**A4. 76.77 percent**

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
round(candy["Tootsie Roll Snack Bars", ]$winpercent, 2)
```

    [1] 49.65

**A5. 49.65 percent**

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

``` r
skimr::skim(candy)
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

**A6. The column “hist” (which likely is representative of the win
percentage) is on a different scale of 0-100 (percentage) versus 0 to 1,
it’s also represented visually intead of numerically (because it’s a
range or percentages based on how frequently each category of candy
falls into that win rate)**

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

**A7. A zero represents that chocolate is not present in that candy and
a 1 represents that it is**

## Some Interesting plots

``` r
library(ggplot2)
```

> Q8. Plot a histogram of winpercent values using both R and ggplot

Base R:

``` r
hist(candy$winpercent)
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-9-1.png)

GGPlot:

``` r
ggplot(candy)+aes(winpercent)+geom_histogram(binwidth=10, fill="steelblue")
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

**A9. No**

> Q10. Is the center of the distribution above or below 50%?

``` r
mean(candy$winpercent)
```

    [1] 50.31676

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

**A10. The center of the distribution is below 50%**

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
choc.ind <- as.logical(candy$chocolate)
chococandies <- candy[choc.ind,]$winpercent
summary(chococandies)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
fruity.ind <- as.logical(candy$fruity)
fruitycandies <- candy[fruity.ind,]$winpercent
summary(fruitycandies)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

**A11. On average chocolate is ranked higher**

> Q12. Is this difference statistically significant?

``` r
ans <- t.test(chococandies, fruitycandies)
round(ans$p.value, 10)
```

    [1] 2.87e-08

**A12. This answer is statistically significant**

# Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

``` r
head(candy[order(candy$winpercent),], n=5)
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

**A13. Nik L Nip, Boston Baked Beans, Chiclets, Super Bubble, and
Jawbusters**

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
tail(candy[order(candy$winpercent),], n=5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Snickers                          1      0       1              1      1
    Kit Kat                           1      0       0              0      0
    Twix                              1      0       1              0      0
    Reese's Miniatures                1      0       0              1      0
    Reese's Peanut Butter cup         1      0       0              1      0
                              crispedricewafer hard bar pluribus sugarpercent
    Snickers                                 0    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Twix                                     1    0   1        0        0.546
    Reese's Miniatures                       0    0   0        0        0.034
    Reese's Peanut Butter cup                0    0   0        0        0.720
                              pricepercent winpercent
    Snickers                         0.651   76.67378
    Kit Kat                          0.511   76.76860
    Twix                             0.906   81.64291
    Reese's Miniatures               0.279   81.86626
    Reese's Peanut Butter cup        0.651   84.18029

**A14. The five most liked are Snickers, Kit Kat, Twix, Reese’s
Minatures and Reese’s Peanut Butter cup**

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-18-1.png)

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
my_cols <- rep("black", nrow(candy))
my_cols[as.logical(candy$peanutyalmondy)] <- "yellow"
my_cols[as.logical(candy$caramel)] <-"tan"
my_cols[as.logical(candy$chocolate)] <- "chocolate"
my_cols[as.logical(candy$fruity)] <- "pink"
my_cols [as.logical(candy$nougat)] <- "grey"
my_cols[as.logical(candy$bar)] <- "brown"



ggplot(candy)+ aes(winpercent, reorder(row.names(candy), winpercent))+geom_col(fill=my_cols) + ylab("") 
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
ggsave(filename="barplot.png", height = 30, width = 25, units="cm")
```

![](barplot.png)

> Q17. What is the worst ranked chocolate candy?

**A17. Sixlets**

> Q18. What is the best ranked fruity candy?

**A18. Starburst**

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

Plot of winpercent vs price percent -what is the best candy to buy

``` r
my_cols[as.logical(candy$fruity)] <- "red"

ggplot(candy) + aes(winpercent, pricepercent, labels=row.names(candy))+geom_point(col=my_cols)+geom_text()
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-21-1.png)

Redo:

``` r
library(ggrepel)

ggplot(candy) + aes(winpercent, pricepercent, labels=row.names(candy))+geom_point(col=my_cols)+geom_text_repel(col=my_cols, max.overlaps = 4)
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

**A19. Reese’s Miniatures**

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
tail(candy[order(candy$pricepercent),], n=5)
```

                           chocolate fruity caramel peanutyalmondy nougat
    Hershey's Special Dark         1      0       0              0      0
    Mr Good Bar                    1      0       0              1      0
    Ring pop                       0      1       0              0      0
    Nik L Nip                      0      1       0              0      0
    Nestle Smarties                1      0       0              0      0
                           crispedricewafer hard bar pluribus sugarpercent
    Hershey's Special Dark                0    0   1        0        0.430
    Mr Good Bar                           0    0   1        0        0.313
    Ring pop                              0    1   0        0        0.732
    Nik L Nip                             0    0   0        1        0.197
    Nestle Smarties                       0    0   0        1        0.267
                           pricepercent winpercent
    Hershey's Special Dark        0.918   59.23612
    Mr Good Bar                   0.918   54.52645
    Ring pop                      0.965   35.29076
    Nik L Nip                     0.976   22.44534
    Nestle Smarties               0.976   37.88719

**A20. 5 most expensive are Hershey’s Special Dark, Mr Good Bar, Ring
pop, Nik L Nip, and Nestle Smarties. Least popular of these are Nik L
Nip.**

## Correlation Analysis

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
#cij

corrplot(cij)
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

**A22. Chocolate and Fruity**

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

**A23. Chocolate and Fruity**

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=TRUE)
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

A score plot of my PCA results:

``` r
ggplot(pca$x)+
  aes(PC1, PC2, label=row.names(pca$x))+
  geom_point(col=my_cols)+
  geom_text_repel(col=my_cols, max.overlaps = 8)
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-26-1.png)

And a nicer version with a plot title, subtitle, caption and point size
scaled by winpercent…

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x)

p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)
```

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 6)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space Map",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), caramel (tan), peanut (yellow), other (black)", caption = "Data from 538")
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-28-1.png)

Generate an interactive map:

``` r
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
##ggplotly(p)
```

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

PCA loadings bar plot:

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation),PC1)) +
  geom_col()+ylab("")
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

**A26. Combination of characteristics that seem to make a winning candy
are obviously the win percent, but this correlates with chocolate candy
type (and more specifically the bar so the chocolate bar), price-percent
also correlates well so contributes. Visualization supports this
conclusion because you can see that chocolate candies tend to be more
popular (on bar plot), and when you plot win percent to price percent,
the chocolates tend to cluster highly. This is also a correlation but
when you plot correlation separately, you see clustering of chocolate to
these other variables that make a winning candy. And finally, the PCA
helps to visualize this clustering and makes it clear (especially in the
bar plot), which characteristics contribute to winning candies**

## Mystery Data Set Analysis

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

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-32-1.png)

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

**A28. 83.49%. This seems like enough to get a 2D representation of the
3D object**

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(scores) +
  aes(PC1, -PC2) +
  geom_point()
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

**A29. It’s a teapot. It does make sense that PCA was able to recover a
recognizable 2D view from 3D data. You preserve as much of the original
data by looking at the spread and projecting the data onto a 2D plane
from your 3D information. What’s lost is the variance of PC3**

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](HalloweenMiniProject_files/figure-commonmark/unnamed-chunk-38-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

**A30. Yes they match, except they differ in sign. PCA is a measure of
variance so the sign doesn’t matter, but the sign can be different in
anticorrelated data.**
