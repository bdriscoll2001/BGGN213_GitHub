# HW Lab 17
Bellana Driscoll: 200477752

``` r
gene <- read.table("rs8067378_ENSG00000172057.6.txt", header = TRUE)
```

> Q13. Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes

``` r
table(gene$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
summary(gene$exp[gene$geno == "A/A"])
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      11.40   27.02   31.25   31.82   35.92   51.52 

``` r
summary(gene$exp[gene$geno == "A/G"])
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      7.075  20.626  25.065  25.397  30.552  48.034 

``` r
summary(gene$exp[gene$geno == "G/G"])
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      6.675  16.903  20.074  20.594  24.457  33.956 

**A13. A/A has 108 samples with the median expression level at 31.25,
A/G has 233 with the median expression level at 25.065, and G/G has 121
with the median expression level at 20.074.**

> Q14. Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

``` r
library(ggplot2)
ggplot(gene, aes(x = geno, y = exp, fill = geno)) +
  geom_boxplot() +
  labs(x = "Genotype", y = "Expression")
```

![](Driscoll_HW17_files/figure-commonmark/unnamed-chunk-3-1.png)

**A14. A/A has a higher relative expression to G/G (median, quartiles
and range). That suggests that the G allele is associated with lower
expression of ORMDL3. This means that SNP does appear to affect
expression of ORMDL3.**
