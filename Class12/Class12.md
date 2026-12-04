# Class 12
Bellana Driscoll: 200477752

## Background

T5he data for this hands-on session comes from a published RNA-seq
experiment where airway smoth muscle cells (ASMs) were treated with
dexamethasone (dex), a synthetic glucorticoid steroid with
anti-inflammatory effects.

## Data Import

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <- read.csv("airway_metadata.csv", row.names=1)
```

``` r
nrow(counts)
```

    [1] 38694

``` r
ncol(counts)
```

    [1] 8

> Q1. How many genes are in this dataset?

**A1. 38694 genes**

> Q2. How many total samples (experiments) and of those how many
> “control” samples are there?

**A2. 8 experiments and 4 are controls**

``` r
metadata
```

                   dex celltype     geo_id
    SRR1039508 control   N61311 GSM1275862
    SRR1039509 treated   N61311 GSM1275863
    SRR1039512 control  N052611 GSM1275866
    SRR1039513 treated  N052611 GSM1275867
    SRR1039516 control  N080611 GSM1275870
    SRR1039517 treated  N080611 GSM1275871
    SRR1039520 control  N061011 GSM1275874
    SRR1039521 treated  N061011 GSM1275875

``` r
table(metadata$dex)
```

    control treated 
          4       4 

## Analysis

Let’s extract out just the “control” samples and then a separate
data.frame with the “treated” samples.

``` r
control.inds <- metadata$dex == "control"
control.counts <- counts[,control.inds]
```

``` r
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

``` r
treated.counts <- counts[, metadata$dex == "treated"]
```

``` r
dim(treated.counts)
```

    [1] 38694     4

> Q3. How would you make the code in the lab sheet for either approach
> more robust? Is there a function that could help here?

**A3. Use rowMeans**

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean)

**A4. See below**

``` r
control.means <- rowMeans(control.counts)
treated.means <-rowMeans(treated.counts)

meancounts <- data.frame(control.means, treated.means)
head(meancounts)
```

                    control.means treated.means
    ENSG00000000003        900.75        658.00
    ENSG00000000005          0.00          0.00
    ENSG00000000419        520.50        546.00
    ENSG00000000457        339.75        316.50
    ENSG00000000460         97.25         78.75
    ENSG00000000938          0.75          0.00

``` r
plot(meancounts)
```

![](Class12_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q5a. Create a scatter plot showing the mean of the treated samples
> against the mean of the control samples. Your plot should look
> something like the following.

**A5a. See below**

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class12_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q5b.You could also use the ggplot2 package to make this figure
> producing the plot below. What geom\_?() function would you use for
> this plot?

**A5b. See below**

``` r
library(ggplot2)

ggplot(meancounts)+
  aes(control.means, treated.means) +
  geom_point(alpha=0.2)
```

![](Class12_files/figure-commonmark/unnamed-chunk-13-1.png)

> Q6. Try plotting both axes on a log scale

**A6. See below**

``` r
ggplot(meancounts)+
  aes(log(control.means), log(treated.means)) +
  geom_point(alpha=0.2)
```

![](Class12_files/figure-commonmark/unnamed-chunk-14-1.png)

We often use the metric of “fold-change” this is just the log fraction
of treated/control

``` r
log2(20/20)
```

    [1] 0

``` r
log2(40/20)
```

    [1] 1

``` r
log2(10/20)
```

    [1] -1

``` r
log2(40/10)
```

    [1] 2

``` r
meancounts$log2fc <- log2(meancounts$treated.means/meancounts$control.means)
```

``` r
head(meancounts)
```

                    control.means treated.means      log2fc
    ENSG00000000003        900.75        658.00 -0.45303916
    ENSG00000000005          0.00          0.00         NaN
    ENSG00000000419        520.50        546.00  0.06900279
    ENSG00000000457        339.75        316.50 -0.10226805
    ENSG00000000460         97.25         78.75 -0.30441833
    ENSG00000000938          0.75          0.00        -Inf

``` r
head(meancounts$log2fc) 
```

    [1] -0.45303916         NaN  0.06900279 -0.10226805 -0.30441833        -Inf

The odd NaN and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we can’t say
anything about them anyway (we have no data for them!)

``` r
to.keep <- rowSums(meancounts [,1:2]) > 10
mycounts <- meancounts[to.keep,]
```

> Q. How many genes do we have left after this filter?

``` r
nrow(mycounts)
```

    [1] 16490

A. 16490 genes

> Q8. How many genes are “upregulated” with a log2fc \>= +2

**A8. 127**

``` r
sum(mycounts$log2fc >= +2)
```

    [1] 127

A. 127 genes

> Q9. How many genes are “downregulated” with a log2fc \>= -2

``` r
sum(mycounts$log2fc <= -2)
```

    [1] 142

**A9. 142**

> Q10. Do you trust these results? Why or why not?

**A10. No, there’s no statistics to show significance**

## DESeq analysis

Okay let’s do this properly and put some stats behind the numbers…

``` r
library(DESeq2)
```

For DESeq we need to supply 3 things in a very specific data structure:

- countData (our counts)
- colData (our metadata)
- design (the setup of our experiments)

``` r
dds <- DESeqDataSetFromMatrix(countData = counts, colData = metadata, design = ~dex)
```

    converting counts to integer mode

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

## Save our results

``` r
write.csv(res, file="my_results.csv")
```

## Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values and is called a Volcano plot:

``` r
ggplot(res)+
  aes(log2FoldChange, -log(padj))+
  geom_point() + 
  geom_vline(xintercept = c(+2,-2), col="red") + 
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12_files/figure-commonmark/unnamed-chunk-30-1.png)

Let’s add some color

``` r
my_cols <- rep("gray", nrow(res))
my_cols[res$log2FoldChange >=2] <- "cyan"
my_cols[res$log2FoldChange <=-2] <- "darkred"
my_cols[res$padj > 0.05] <- "gray"

ggplot(res)+
  aes(log2FoldChange, -log(padj))+
  geom_point(col=my_cols) + 
  geom_vline(xintercept = c(+2,-2), col="red") + 
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12_files/figure-commonmark/unnamed-chunk-31-1.png)

\##Adding annotation data

``` r
library("AnnotationDbi")
library("org.Hs.eg.db")
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

> Q11. Run the mapIds() function two more times to add the Entrez ID and
> UniProt accession and GENENAME as new columns called
> res$entrez, res$uniprot and res\$genename.

**A11. See below**

``` r
res$symbol < mapIds(org.Hs.eg.db, keys=rownames(res), keytype = "ENSEMBL", column = "SYMBOL")
```

    'select()' returned 1:many mapping between keys and columns

    logical(0)

``` r
res$genename <- mapIds(org.Hs.eg.db, keys=rownames(res), keytype = "ENSEMBL", column = "GENENAME")
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db, keys=rownames(res), keytype = "ENSEMBL", column = "ENTREZID")
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 8 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj               genename      entrez
                    <numeric>            <character> <character>
    ENSG00000000003  0.163017          tetraspanin 6        7105
    ENSG00000000005        NA            tenomodulin       64102
    ENSG00000000419  0.175937 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961682 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815805 FIGNL1 interacting r..       55732
    ENSG00000000938        NA FGR proto-oncogene, ..        2268

``` r
write.csv(res, file="my_results_annotated.csv")
```
