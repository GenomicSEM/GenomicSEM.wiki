Welcome to the summaryGSEM wiki!

This is a placeholder with micro tutorial for Andrew and Eliot. The LDSC function now is a packadge. Download all files but the readme put into a folder called `GenomicSEM` and then load the package as:


```
setwd("GenomicSEM/")
install("GenomicSEM")
```

The only function in the package is called "LDSC" for now. The arguments it takes are 1. a vector of file names/paths to files which point to the munged sumstats. 2&3 vectors of population and sample prevalence of equal length, where if a trait is continuous the value should equal NA and finally the folder in which the LD scores and weights are stored (usually the same folder, and usually: "eur_w_ld_chr/").

The code below should enable you to run the function if you have the munged sumstats for bipolar disorder and schizophrenia used for the original LD score tutorial in your working directory as well as the LD scores in a subfolder called: "eur_w_ld_chr/"

```

ld <- "eur_w_ld_chr/"
wld <- "eur_w_ld_chr/"
traits <- c("scz.sumstats.gz","bip.sumstats.gz")
pop.prev <- c(.05,.05)
sample.prev <- c(.4,.4)

output <- LDSC(traits=traits,population.prev =pop.prev ,sample.prev = sample.prev ,ld=ld,wld = wld )

```

The oubject output is a list with 5 named variables in it: `output$S` is the covariance matrix (on the liability scale). Notwe I used fictive prevalence in the code above so the results in S are slightly different then they would be in the original `LDSC` tutorial. the list also contains `output$V` which is the error variance covariance matrix in the format expected by lavaan, and `output$I` which is the matrix of intercepts and cross trait intercepts. It also contains `output$N` which contains the sample sizes and sqrt(N1N2) for the co-heritabilities and `output$m` which s the number of SNPs used to construct the LD score.
 


