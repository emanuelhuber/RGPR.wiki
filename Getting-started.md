
Feel free to contact me if you have any troubles, questions, comments, wishes, etc.

emanuel.huber@alumni.ethz.ch


## Software

1. Download R from the [R Cran website](http://cran.r-project.org) and install it.
2. Optionally install a R-editor:
  * [Notepad++](https://notepad-plus-plus.org/) combined with [NppToR](https://sourceforge.net/projects/npptor/)
  * [Rstudio](https://www.rstudio.com/)
  * [RKward](https://rkward.kde.org/)
3. If necessary, learn some R basics:
  * [An interactive introduction to R](http://tryr.codeschool.com)
  * [Short R introduction](http://cran.r-project.org/doc/contrib/Torfs+Brauer-Short-R-Intro.pdf) 
  * [R course](http://www.rochester.edu/college/psc/thestarlab/help/rcourse/R-Course.pdf)

## Install and load `RGPR`

```{r,eval=FALSE}
require("devtools")   # package "devtools" used to install RGPR
devtools::install_github("emanuelhuber/RGPR")  # install RGPR
library(RGPR)   # load RGPR in the current R session
```
Note: if necessary, use the `lib` argument of the function `install_github()` to define the library directory where to install the package. 
For example with Ubuntu: `devtools::install_github("username/packagename", lib="/usr/lib/R/library/")`.

### Error 'C:\Program is not recognized as an internal or external command'

``uninstall R

``re-install R/Rtools/Rstudio on C: (not C:\Program Files)

``Go to your windows variables (Controll Panel)

``Edit PATH field with the following path: C:\R\R-3.0.1\bin;C:\R\R-3.0.1\bin\i386;C:\R\R-3.0.1\bin\x64;

[from here](https://github.com/ramnathv/slidify/issues/247)

[check also](https://cran.r-project.org/bin/windows/rw-FAQ.html#How-do-I-install-R-for-Windows_003f)

Maybe, update the filepath to R in the manager!!!



## Tutorials

Check the companion website for tutorials:

[http://emanuelhuber.github.io/RGPR/](http://emanuelhuber.github.io/RGPR/)

## Recommended directory/file organisation

```
/name_of_survey   (put your R-script)
    /maps         (maps, sketches of the GPR survey)
    /processing   (the processed files, use sub-directories)
    /rawGPR       (the raw data, never modify this files)
    /topo         (topographic data)
        /GPS            (GPS data, converted in shapefiles)
        /totalStation   (topographic data measured with a total station)
        /elevationGPR   (if available, 1 file for each GPR file containing
                         the x,y,z coordinates of every traces)
```
