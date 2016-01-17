
# Softwares

1. Download R from the [R Cran website](http://cran.r-project.org) and install it.
2. Install an R-editor:
  * Notepad++ combined with NppToR
  * Rstudio
  * RKward
3. If required, learn some R basics:
  * [An interactive introduction to R](http://tryr.codeschool.com)
  * [Short R introduction](http://cran.r-project.org/doc/contrib/Torfs+Brauer-Short-R-Intro.pdf) 
  * [R course](http://www.rochester.edu/college/psc/thestarlab/help/rcourse/R-Course.pdf)

# Installation of `RGPR`

```{r,eval=FALSE}
required("devtools")
devtools::install_github("username/packagename")
```
Note: if necessary, use the `lib` argument of the function `install_github()` to define the library directory where to install the package. Example: `devtools::install_github("username/packagename", lib="/usr/lib/R/library/")`.

# Load the package `RGPR`
```{r,eval=FALSE}
library(RGPR)
```