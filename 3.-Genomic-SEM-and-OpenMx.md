### GenomicSEM and OpenMx

Below we have a tutorial on how to use `OpenMx` to fit a structural equation model to GWAS summary statistics processed using `GenomicSEM`.

Note that in `OpenMx` we can use WLS, or DWLS estimators, but cannot used DWLS followed by a sandwich correction of the standard errors (the preferred method of estimation). If the GWAS are based on large samples (N > 100.000) and have high SNP heritability we recommend OpenMx users use WLS, if the GWAS are based on medium samples (N 30.000-100.000) or the sample overlap between GWAS is minimal we would recommend DWLS. As a result of these differences in approach outcomes will not be identical between lavaan en OpenMx.

Model fit statistics are available for lavaan but not OpenMx, implementing these for OpenMx is high on our to-do list. 

### Genetic multiple regression in OpenMx

For this example you are required to install GenomicSEM, which in turn requires the `devtools` packadge is installed. You also need a recent version of OpenMx to be installed. To make a path model of the final fitted model we also require `semPlot` to be installed



```{r}
library("devtools")
#install("GenomicSEM")
require(GenomicSEM)
require(OpenMx)
require(semPlot)
```

In the example we will asses wheter the correaltions between Bipolar disorder and educational attainment, schizophrenia and educational attainment and ADHD and educational attainment. This is an extension of the model presented in Grotzinger et al., and conceptually similar to ["GWIS"](https://www.ncbi.nlm.nih.gov/pubmed/27616482) a method described in Nieuweboer et al. (2016) 

### Using GenomicSEM to produce the matrices S and V.

To enable structural equation modelling we first run `GSEM.proces.covStruct` the function that takes care of estimating a genetic covariance matrix, scaling it to the liability scale and producing an error variance-covariance matrix based on GWAS summary data. 

```{r}
Data <- GSEM.proces.covStruct(traits =c("ADHD_2017.LDSC.sumstats.gz","bip.sumstats.gz","scz2.sumstats.gz","EduYears_Full.LDSC.sumstats.gz"),sample.prev = c(.36,.5,.43,NA),population.prev = c(.06,.01,.01,NA),ld ="eur_w_ld_chr/",wld="eur_w_ld_chr/" )

rownames(Data$V) <- c("adhd~~adhd","adhd~~bip","adhd~~scz","adhd~~EA","bip~~bip","bip~~scz","bip~~EA","scz~~scz","scz~~EA","EA~~EA") 
colnames(Data$V) <- rownames(Data$V) 
rownames(Data$S) <- c("adhd", "bip", "scz", "EA")
colnames(Data$S) <- rownames(Data$S)

Data$W <- round(solve(Data$V),4)
Data$Sr <- round(Data$S,4)
```

### Using OpenMx to fit a genetic multiple regression:

After data preparation we provide the data to OpenMx (where we set the N to 2, and forgo interpretation of the model fit statistics). 

First we construct an `mxData` object:


```{r}
dataCov  <-mxData(Data$Sr, numObs = 2, means = NA, type = "acov", acov=Data$W, fullWeight=Data$W)
```

Now we are ready to specify a regression model, first we specify all variances and covariances, and regresisons as paths.

```{r}
# variance paths
varPaths     <- mxPath( from=c("adhd","bip","scz","EA"),  arrows=2,
                        free=T,lbound = 0, values = c(1,1,1,1), labels=c("var1","var2","var3","res_EA") )


# covariance between the "predictors" 
covPaths1     <- mxPath( from="adhd", to="bip", arrows=2,
                        free=TRUE, values=0.5, labels="cov1" )

covPaths2     <- mxPath( from="adhd", to="scz", arrows=2,
                        free=TRUE, values=0.5, labels="cov2" )

covPaths3     <- mxPath( from="bip", to="scz", arrows=2,
                        free=TRUE, values=0.5, labels="cov3" )

```

And then we specify all regression paths (with are unidirectional):

```{r}
# regression weights
regPaths     <- mxPath( from=c("adhd","bip","scz"), to="EA", arrows=1,
                        free=c(T,T,T), values=0, labels=c("beta1_adhd","beta1_bip","beta1_scz") )
```

We combine all the objects which hold the specified paths into a single model:

```{r}
# Specify the model:
multiRegModel <- mxModel("Multiple Regression Path Specification", type="RAM",
                         dataCov, manifestVars=c("adhd","bip","scz","EA"),
                         varPaths, covPaths1,covPaths2,covPaths3, regPaths)


```

When using a path specification of the model in `OpenMx`, the fit function is always RAM which is indicated by using the type argument. We don’t have to specify the fit function explicitly with an `mxExpectation()` and `FitFunction()` argument, instead we simply add the following argument to the model: `type="RAM"`

And we then we fit the model:

```{r}
multiRegFit <- mxRun(multiRegModel)
```
And obtain a summary of the results:

```{r}
summary(multiRegFit)
```
The summary contains all (unstandardised)parameter estimates and their standard error. The ratio of parameter over the standard error can be used to obtain a test statistics (Z) and perform null-hypothesis significance testing (a wald test).

```
Summary of Multiple Regression Path Specification 
 
free parameters:
         name matrix  row  col    Estimate   Std.Error lbound ubound
1  beta1_adhd      A   EA adhd -0.36346226 0.042852838              
2   beta1_bip      A   EA  bip  0.23156837 0.086618127              
3   beta1_scz      A   EA  scz -0.10649138 0.107596563              
4        var1      S adhd adhd  0.24049946 0.015704538      0       
5        cov1      S adhd  bip  0.01129980 0.015234471              
6        var2      S  bip  bip  0.28989988 0.028292295      0       
7        cov2      S adhd  scz  0.02069979 0.006863743              
8        cov3      S  bip  scz  0.14859993 0.011841069              
9        var3      S  scz  scz  0.13979988 0.006145242      0       
10     res_EA      S   EA   EA  0.07202653 0.007928902      0       

Model Statistics: 
               |  Parameters  |  Degrees of Freedom  |  Fit (r'Wr units)
       Model:             10                      0         2.346748e-09
   Saturated:             10                      0         0.000000e+00
Independence:              4                      6                   NA
Number of observations/statistics: 100/10

chi-square:  χ² ( df=0 ) = 0,  p = 1
Information Criteria: 
      |  df Penalty  |  Parameters Penalty  |  Sample-Size Adjusted
AIC:              0                20.0000                       NA
BIC:              0                46.0517                 14.46919
CFI: NA 
TLI: 1   (also known as NNFI) 
RMSEA:  0  [95% CI (NA, NA)]
Prob(RMSEA <= 0.05): NA
To get additional fit indices, see help(mxRefModels)
timestamp: 2017-11-23 12:08:44 
Wall clock time: 0.6541486 secs 
optimizer:  CSOLNP 
OpenMx version number: 2.8.3 
Need help?  See help(mxSummary) 
```

To generate a path diagram of the model we fitted we can use the package semPlot: 

```{r}
diagram <- semPlotModel(multiRegFit)
semPaths(diagram ,residuals = T,what="std",style="OpenMx",layout="tree2",rotation=2,sizeMan = 8,shapeMan = "circle",curve=2,nCharNodes = 4,edge.color ="black",edge.label.cex = 1)
```

Running the model produced the (standardized) path loadings which feature in the path diagram below. Where Schizophrenia and EA are positively correlated, when considered in conjunction with bipolar disorder, and ADHD, their relation is negative. The relation between ADHD and EA is about equal to the actual correlation between the two, reflecting the fact that ADHD has an influence on educational attainment separate from the influences exerted by bipolar disorder and schizophrenia.

![](https://github.com/MichelNivard/GenomicSEM/blob/master/figures/Rplot.png)

Some caveats apply, while we specify _directional_ effects, we actually have no evidence that the direction of effect reflects a true causal path. Techniques like _mendelian randomization_ may enable us to make causal claims, or at least enable us to reject certain causal claims. 
