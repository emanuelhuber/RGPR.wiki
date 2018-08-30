RGPR is a package for R to read, write, analyse and visualise ground-penetrating radar (GPR) data.

---
**Note** 

This wiki is under construction. Check rather the companion website for more info, tutorials, etc. at [http://emanuelhuber.github.io/RGPR/](http://emanuelhuber.github.io/RGPR/)

---


# RGPR: a free and open-source software package for ground-penetrating radar (GPR) data processing


RGPR is a free and open-source software package to read, export, analyse, process and visualise *ground-penetrating radar* (GPR) data. RGPR is written in [R](https://cran.r-project.org/), a high-level  programming language for statistical computing and graphics that is freely available under the GNU General Public License and runs on Linux, Windows and MacOS.


## Note

* supported binary formats: 
    
    - [x] Sensors & Software file format (.DT1, .HD)
    - [x] MALA file format (.rd3, .rad)
    - [x] SEG-Y file format (.sgy) from RadSys Zond GPR device
    
    Do you miss your preferred file format? Send me the file format description with a test file and I will adapt the RGPR-package to support this file format. 
    
* RGPR only support reflection data such as surface-based GPR data (no support for cross-borehole GPR data)
* the documentation is still incomplete (but check the tutorials, http://emanuelhuber.github.io/RGPR)

This is an ongoing project.
If you have any questions, don't hesitate to contact me:

emanuel.huber@alumni.ethz.ch

Thank you!

## Online tutorials
Check the companion website for more info, tutorials, etc.

http://emanuelhuber.github.io/RGPR

## How to install/load

```r
if(!require("devtools")) install.packages("devtools")
devtools::install_github("emanuelhuber/RGPR")
library(RGPR)

frenkeLine00  # data from the package

plot(frenkeLine00)

```

