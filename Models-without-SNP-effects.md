# Models without SNP Effects

There are three primary steps necessary to running a structural model that does not include SNP effects. The first is to prepare the summary statistics for multivariate LD-Score regression. We note here that the user can use previous munge filed produced by the LD-Score regression packages, but that our package is also capable of preparing the summary statistics. In the process of preparing the summary statistics, it is also important to know that for case/control designs you should provide the total sample size and NOT the effective sample size. Both the original LDSC software and Genomic SEM correct for disproportionate numbers of cases/controls by using the input percentage of cases/controls for estimation of liability scale heritabilities and covariances. In order to use our package to prep the summary statistics [this will get filled in once the processing function is updated]


The second step is to run multivariate LD-Score regression to obtain the genetic covariance (i.e., S) matrix and corresponding sampling covariance matrix (i.e., V). This is achieved by running the GSEM.process.covStruct function. The function takes 5 arguments:  
1. a vector of file names/paths to files which point to the munged sumstats. 
2. A vectors of population prevalences of equal length. If the trait is continuous, the values should equal NA.
3. A vector of samples prevalences. Again, if the trait is continuous the values should equal NA.
4/5. A folder of LD scores and weights. These are typically the same folder, and in the original LD score package was called "eur_w_ld_chr". We use the same LD scores and weights for our application, though the user can supply their own if desired. Your LD folder should be in a subdirectory of the folder where your munged summary statistics are stored. 

The following example takes 

ld <- "eur_w_ld_chr/"
wld <- "eur_w_ld_chr/"
traits <- c("scz.sumstats.gz","bip.sumstats.gz")
pop.prev <- c(.05,.05)
sample.prev <- c(.4,.4)

output <- GSEM.process.covStruct(traits=traits,population.prev =pop.prev ,sample.prev = sample.prev ,ld=ld,wld = wld )

GSEM.process.covStruct(c("mood1920.sumstats.gz","misery1930.sumstats.gz", "irrit1940.sumstats.gz","hurt1950.sumstats.gz", "fedup1960.sumstats.gz", "nervous1970.sumstats.gz", "worry1980.sumstats.gz", "tense1990.sumstats.gz", "embarass2000.sumstats.gz", "nerves2010.sumstats.gz", "lonely2020.sumstats.gz", "guilt2030.sumstats.gz"), c(0.451,0.427,0.28,0.556,.406,.237,.568,.171,.478,.213,.177,.283), c(0.451,0.427,0.28,0.556,.406,.237,.568,.171,.478,.213,.177,.283),  "eur_w_ld_chr/", "eur_w_ld_chr/")

Things to know:
Enter the total sample size
Whatever reference file you used should name the reference and alternative allele as A1 and A2, respectively. 





The code below should enable you to run the function if you have the munged sumstats for bipolar disorder and schizophrenia used for the original LD score tutorial in your working directory as well as the LD scores in a subfolder called: "eur_w_ld_chr/"

```

ld <- "eur_w_ld_chr/"
wld <- "eur_w_ld_chr/"
traits <- c("scz.sumstats.gz","bip.sumstats.gz")
pop.prev <- c(.05,.05)
sample.prev <- c(.4,.4)

output <- LDSC(traits=traits,population.prev =pop.prev ,sample.prev = sample.prev ,ld=ld,wld = wld )

```

The oubject output is a list with 5 named variables in it: `output$S` is the covariance matrix (on the liability scale). Note I used fictive prevalence in the code above so the results in S are slightly different then they would be in the original `LDSC` tutorial. the list also contains `output$V` which is the error variance covariance matrix in the format expected by lavaan, and `output$I` which is the matrix of intercepts and cross trait intercepts. It also contains `output$N` which contains the sample sizes and sqrt(N1N2) for the co-heritabilities and `output$m` which s the number of SNPs used to construct the LD score.
 

