# Models without SNP Effects

There are three primary steps necessary to running a structural model that does not include SNP effects. The first is to prepare the summary statistics for multivariate LD-Score regression. We note here that the user can use previous munge filed produced by the LD-Score regression packages, but that our package is also capable of preparing the summary statistics. In the process of preparing the summary statistics, it is also important to know that for case/control designs you should provide the total sample size and NOT the effective sample size. Both the original LDSC software and Genomic SEM correct for disproportionate numbers of cases/controls by using the input percentage of cases/controls for estimation of liability scale heritabilities and covariances. In order to use our package to prep the summary statistics [this will get filled in once the processing function is updated]


The second step is to run multivariate LD-Score regression to obtain the genetic covariance (i.e., S) matrix and corresponding sampling covariance matrix (i.e., V). This is achieved by running the GSEM.process.covStruct function. We note that it would not be appropriate in this case to take output from runs of the original LD score regression to construct by hand the S and V matrix. This is because the sampling covariances that occupy the off-diagonal elements of the V matrix could not be filled in. The GSEM.process.covStruct function takes 5 arguments:  
1. a vector of file names/paths to files which point to the munged sumstats. 

2. A vectors of population prevalences of equal length. If the trait is continuous, the values should equal NA.

3. A vector of samples prevalences. Again, if the trait is continuous the values should equal NA.

4/5. A folder of LD scores and weights. These are typically the same folder, and in the original LD score package was called "eur_w_ld_chr". We use the same LD scores and weights for our application, though the user can supply their own if desired. Your LD folder should be in a subdirectory of the folder where your munged summary statistics are stored. The following example takes summary statistics for the p-factor and runs multivariate LD score regression. 

```
ld <- "eur_w_ld_chr/"
wld <- "eur_w_ld_chr/"
traits <- c("scz.sumstats.gz", "bip.sumstats.gz", "dep.sumstats.gz", "PTSD.sumstats.gz", "anxiety.sumstats.gz")
pop.prev <- c(.44,.45,.49,.25,.32)
sample.prev <- c(.01,.01,.16,.08,.29)

output <- GSEM.process.covStruct(traits, population.prev, sample.prev, ld, wld)
```

The output is a list with 5 named variables in it: `output$S` is the covariance matrix (on the liability scale).  `output$V` which is the sampling covariance matrix in the format expected by lavaan, and `output$I` is the matrix of intercepts and cross-trait (i.e., bivariate) intercepts. It also contains `output$N` which contains the sample sizes and sqrt(N1N2) for the co-heritabilities and `output$m` which is the number of SNPs used to construct the LD score. If you are going to be running a number of Genomic SEM models it may be useful to save the output of the multivariate LDSC function as an .rData object for later use so the function need not be run again. 

The third step is to run the model using either one of the pre-packaged models or a user-specified model. We currently offer a pre-packaging of a common factor model that we will apply in this case. The common factor function is called GSEM.model.1factor_noSNP and only takes two arguments: 
1. The output object from multivariate LD-Score regression
2. Whether you want to use 2S-DWLS-R or 2S-ML-R estimation. 

GSEM.model.1factor_noSNP

Things to know:
Enter the total sample size
Whatever reference file you used should name the reference and alternative allele as A1 and A2, respectively. 







