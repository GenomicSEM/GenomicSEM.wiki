Welcome to the summaryGSEM wiki!

This is a placeholder with micro tutorial for Andrew and Eliot. The LDSC function I developed takes 5 arguments and had 4 dependencies. Lets ebgin with laoding the dependencies:

```
install.packages(plyr)
install.packages(e1071)
install.packages(readr)
install.packages(gdata)
```

We then proceed to source the function which you can download from this github page:


```
source("LDSC_function.R")
```

The function is called "LDSC" for now. The arguments it takes are 1. a vector of file names/paths to files which point to the munged sumstats. 2&3 vectors of population and sample prevalences of equal ength, where if a trait is continous the value should equal NA and 4&% the folder in which the LD scores and weightes are stored (usually the same folder, and usually: "eur_w_ld_chr/".

The code below should enable you to run the function if you have the munged sumstats for biplar disorder and schizophrenia used for the original LD score tutorial in your working directory as well as the LD scores in a subfolder called: "eur_w_ld_chr/"

```

ld <- "eur_w_ld_chr/"
wld <- "eur_w_ld_chr/"
traits <- c("scz.sumstats.gz","bip.sumstats.gz")
pop.prev <- c(.05,.05)
sample.prev <- c(.4,.4)

output <- LDSC(traits=traits,population.prev =pop.prev ,sample.prev = sample.prev ,ld=ld,wld = wld )

```


 


