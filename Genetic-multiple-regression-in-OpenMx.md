
### Genetic multiple regression in OpemMx

For this example you are required to install GenomicSEM, which in turn requires the `devtools` packadge is installed. You also need a recent version of OpenMx to be installed. To make a path model of the final fitted model we ralso require `semPlot` to be installen



```{r}
library("devtools")
#install("GenomicSEM")
require(GenomicSEM)
require(OpenMx)
require(semPlot)
```

In the example we will asses wheter the correaltions between Bipolar disorder and educational attainment, schizophrenia and educational attainment and ADHD and educational attainment. This is an extension of the model rpesented in Grotzinger et al, and consetually simular to "GWIS" a method dexc4iobed in Nieuweboer et al (2016) \link{https://www.ncbi.nlm.nih.gov/pubmed/27616482} 



```{r}
Data <- LDSC(traits =c("ADHD_2017.LDSC.sumstats.gz","bip.sumstats.gz","scz2.sumstats.gz","EduYears_Full.LDSC.sumstats.gz"),sample.prev = c(.36,.5,.43,NA),population.prev = c(.06,.01,.01,NA),ld ="eur_w_ld_chr/",wld="eur_w_ld_chr/" )

rownames(Data$V) <- c("adhd~~adhd","adhd~~bip","adhd~~scz","adhd~~EA","bip~~bip","bip~~scz","bip~~EA","scz~~scz","scz~~EA","EA~~EA") 
colnames(Data$V) <- rownames(Data$V) 
rownames(Data$S) <- c("adhd", "bip", "scz", "EA")
colnames(Data$S) <- rownames(Data$S)

Data$W <- round(solve(Data$V),4)
Data$Sr <- round(Data$S,4)
```



```{r}
dataCov  <-mxData(Data$Sr, numObs = 100, means = NA, type = "acov", acov=Data$W, fullWeight=Data$W)
```


```{r}
# variance paths
varPaths     <- mxPath( from=c("adhd","bip","scz","EA"),  arrows=2,
                        free=T,lbound = 0, values = c(1,1,1,1), labels=c("var1","var2","var3","res_EA") )
# covariance of x and z
covPaths1     <- mxPath( from="adhd", to="bip", arrows=2,
                        free=TRUE, values=0.5, labels="cov1" )

covPaths2     <- mxPath( from="adhd", to="scz", arrows=2,
                        free=TRUE, values=0.5, labels="cov2" )

covPaths3     <- mxPath( from="bip", to="scz", arrows=2,
                        free=TRUE, values=0.5, labels="cov3" )

```

```{r}
# regression weights
regPaths     <- mxPath( from=c("adhd","bip","scz"), to="EA", arrows=1,
                        free=c(T,T,T), values=0, labels=c("beta1_adhd","beta1_bip","beta1_scz") )
```


```{r}
# Specify the model:
multiRegModel <- mxModel("Multiple Regression Path Specification", type="RAM",
                         dataCov, manifestVars=c("adhd","bip","scz","EA"),
                         varPaths, covPaths1,covPaths2,covPaths3, regPaths)


```


```{r}
multiRegFit <- mxRun(multiRegModel)
```


```{r}
summary(multiRegFit)
```



```{r}
diagram <- semPlotModel(multiRegFit)
semPaths(diagram ,residuals = T,what="std",style="OpenMx",layout="tree2",rotation=2,sizeMan = 8,shapeMan = "circle",curve=2,nCharNodes = 4,edge.color ="black",edge.label.cex = 1)
```

Running the model produces the following (standardized) path loadings. Where Schizophrenia and EA are positively correlated, when considered in conjunction with bipolar disorder, and ADHD, their relation is negative. The relation between ADHD and EA is about equal to the actual correlation between the two, reflecting the fact that ADHD has an influence on educational attainment separate from the influences excerted by bipolar disorder and schizophrenia.

![](https://github.com/MichelNivard/GenomicSEM/blob/master/figures/Rplot.png)

Some caveats apply, while we specify _directional_ effects, we actually have no evidence that the direction of effect reflects a true causal path. techniques like _mendelian randomization_ may enable us to make causal claims, or at least enable us to reject certain causal claims. 