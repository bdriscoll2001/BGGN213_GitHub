# Class 06: R Functions
Bellana Drisocll

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x,y=0,z=0){
  x + y + z
}
```

We can test it out

``` r
add (1,100)
```

    [1] 101

``` r
add (c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add (100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does nhot supply
one (like our `y` input above)

What if I wanted to run our `add()` function on 3 inputs?

``` r
add (1,100,10)
```

    [1] 111

Side note: R has the ability to take any number of inputs that you don’t
have to spell out like our `x`, `y` and `z` via `...` called “dots” or
“ellipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a little function to generate random nucleotide sequences of a
user specified length.

A useful function to get us started here is the base R `sample()`
function.

Random di-nucleotide sequence

``` r
sample(x=c("A","C","G","T"), size=2)
```

    [1] "G" "C"

Try again with `Replace=TRUE`

``` r
sample(x=c("A","C","G","T"), size=5, replace=TRUE)
```

    [1] "A" "C" "G" "G" "T"

This is our working “snipet” of code that does what we want so lets make
it a function

``` r
generate_dna <- function(seqlength=25){
  sample (c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "G" "G" "G" "A" "G" "G"

``` r
x <-generate_dna(6)
x
```

    [1] "A" "G" "A" "G" "T" "T"

### Optional format switch

At the minute our function returns sequences like: “A” “T” “T” “A” “A”
“T” (i.e. a multi-element character vector)

We may want it to look like: “ATTAAT” (which will likely be more useful)

A base R function that might help us here is `paste()`

``` r
paste(x,collapse="")
```

    [1] "AGAGTT"

``` r
generate_dna <- function(seqlength=25){
  n <- sample (c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
  paste(n,collapse="")
}
```

``` r
generate_dna()
```

    [1] "GCTGTCGGATAATTTCAACACGTGC"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  n <- sample (c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
  
  if(fasta) {
    n <- paste(n,collapse="")
  }
  
  return (n)
}
```

``` r
x <- generate_dna(6, fasta=TRUE)
x
```

    [1] "CTACGA"

``` r
x <- generate_dna(6, fasta=FALSE)
x
```

    [1] "A" "G" "T" "A" "C" "G"

``` r
x
```

    [1] "A" "G" "T" "A" "C" "G"

We want FASTA format like the rest of the world uses

> len6 AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  n <- sample (c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
  
  if(fasta) {
    id <- paste(">len",seqlength, sep="")
    n <- paste(n,collapse="")
    cat(id, "\n", n)
  }
  return (n)
}
```

``` r
x <- generate_dna(6)
```

    >len6 
     CTAGAC

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format

``` r
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I",
        "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
```

``` r
generate_protein <- function(seqlength=13, fasta=TRUE) {
  n <- sample(aa, size=seqlength, replace=TRUE)
  
  if(fasta) {
    id <- paste(">len",seqlength, sep="")
    n <- paste(n,collapse="")
    cat(id, "\n", n)
  }
  return (n)
}
```

``` r
x <- generate_protein()
```

    >len13 
     FNWGQIYYHWEGP

Q. Use our new `generate_protein()` function to make a series of random
protein sequences ranging from 6 to 13 amino acids in length

``` r
generate_protein <- function(seqlength=25, fasta=TRUE) {
  n <- sample(aa, size=seqlength, replace=TRUE)
  
  if(fasta) {
    id <- paste(">len",seqlength, sep="")
    n <- paste(n,collapse="")
    cat(id, "\n", n, "\n")
  }
  return(n)
}
```

Use the for loop

``` r
for(i in 6:13){
  x<-generate_protein(i)
}
```

    >len6 
     PDWVLF 
    >len7 
     MPYFWGK 
    >len8 
     YVKFWQTC 
    >len9 
     HCMQESKEG 
    >len10 
     SDCQPEVYEC 
    >len11 
     LINNFSNKYDC 
    >len12 
     TRKTGEQDCNKY 
    >len13 
     LTNKHVCSMCWVC 

Use the `sapply` function

``` r
x <- sapply(6:13, generate_protein)
```

    >len6 
     EPANNF 
    >len7 
     RIMCFLV 
    >len8 
     SWMMKGMY 
    >len9 
     SMDQDSRMW 
    >len10 
     MIFIMHQWLG 
    >len11 
     FAYCYNECIYL 
    >len12 
     DQRTKNVHVKNS 
    >len13 
     HLCQENYMWNSPW 

``` r
x
```

    [1] "EPANNF"        "RIMCFLV"       "SWMMKGMY"      "SMDQDSRMW"    
    [5] "MIFIMHQWLG"    "FAYCYNECIYL"   "DQRTKNVHVKNS"  "HLCQENYMWNSPW"

> Q. Are these sequences unique in Nature. To test this we will BLASTp
> all of them against the NR database.

| Length | %Cov | %Ide | Unique |
|--------|------|------|--------|
| 6      | 100  | 100  | No     |
| 7      | 100  | 100  | No     |
| 8      | 100  | 87.5 | Yes    |
| 9      | 89   | 100  | Yes    |
| 10     | 90   | 100  | Yes    |
| 11     | 91   | 90   | Yes    |
| 12     | 92   | 81.8 | Yes    |
| 13     | 85   | 73   | Yes    |

> Q. At which sequence length do your randomly generated peptides start
> to look ‘unique in nature’

**They start to look unique at 9 peptides for me (but average is 8-9
peptides).**

> Q. Speculate why very short random peptides are almost always found in
> nr, while longer ones typically are not. Your answer should refer both
> to the size of the sequence space (20^L for a peptide of length L) and
> to the size of the known protein universe.

**Short random peptides are almost always found because the
possibilities for those peptides (20^L) are much smaller than the size
of the known protein universe.**

## Q6. Connecting to Immunology

> Q. In 3-6 sentences, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides?

**The minimum length is 8-9 peptides based on what we see in Q5. It’s a
bad design for the immune system to present very short peptides because
you lose specificity. Since we found that short peptides are more likely
to have non-unique sequence identities, the immune system would be
promiscuously attacking without any specificity of the antibody-antigen
with short peptides.**
