
# Software

1. Download R from the [R Cran website](http://cran.r-project.org) and install it.
2. Optionally install a R-editor:
  * [Notepad++](https://notepad-plus-plus.org/) combined with [NppToR](https://sourceforge.net/projects/npptor/)
  * [Rstudio](https://www.rstudio.com/)
  * [RKward](https://rkward.kde.org/)
3. If necessary, learn some R basics:
  * [An interactive introduction to R](http://tryr.codeschool.com)
  * [Short R introduction](http://cran.r-project.org/doc/contrib/Torfs+Brauer-Short-R-Intro.pdf) 
  * [R course](http://www.rochester.edu/college/psc/thestarlab/help/rcourse/R-Course.pdf)

# Install and load `RGPR`

```{r,eval=FALSE}
require("devtools")   # package "devtools" used to install RGPR
devtools::install_github("emanuelhuber/RGPR")  # install RGPR
library(RGPR)   # load RGPR in the current R session
```
Note: if necessary, use the `lib` argument of the function `install_github()` to define the library directory where to install the package. 
For example with Ubuntu: `devtools::install_github("username/packagename", lib="/usr/lib/R/library/")`.

# Recommended directory/file organisation

```/name_of_survey

    /maps   

    /processing

    /rawGPR

    /topo

        /GPS

        /totalStation

        /elevationGPR
```
