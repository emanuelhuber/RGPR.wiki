# Variables / objects
## Naming:
* `myVariableName`
* variable names should be nouns
* `fPath` (instead of filePath, fileName, filename, path)

# Functions
* don't repeat yourself
* keep functions as simple as possible (generally each function does one thing)
* each function should either returns an object, or has a side-effect
* processing functions should return the processed object in the same format (such that the processing functions could be combined in a pipeline)
* function arguments defining a window length (or similar): argument in time or length unit (not in number of points/pixels)

## Naming
* `doThatThing()`
* function name should be a verb
* Favour explicit, lengthy names, over short, implicit, names
* Make sure that function families are identified by a common prefix, not a common suffix.
* private function starts with a dot. Example: `.myPrivateFunction()`.

## S4
* with generic method: use exactly the same arguments as the existing methods. To know the arguments of a method use `args(myMethod)`.
* empty slot should have length 0: `length(object@mySlot) = 0`. Therefore, use: 
    + `character(0)` (instead of `""`, because `length("") = 1`),
    + `matrix(ncol = 0, nrow = 0)`,
    + `numeric(0)`,
    + `integer(0)`,
    + `list()`




# Code style
* spacing
    ```r
    average <- mean(feet/12 + inches, na.rm = TRUE)
    sqrt(x^2 + y^2)
    x <- 1:10
    base::get
    y ~ x
    tribble( 
      ~col1, ~col2,
      "a", "b"
    )

    # and not
    average<-mean(feet/12 + inches,na.rm=TRUE)
    sqrt(x ^ 2 + y ^ 2)
    x <- 1 : 10
    base :: get
    y~x
    ```
* Line length: 80 characters
    Split file names, warning and error messages, e.g.,
    ```r
    warning("This a very, very, very long",
            "warning")
    ```
* Assignment: Use <-, not =, e.g.,
    ```r
    x <- 10 + y
    # and not
    x = 10 + y
    ```
* Indenting
    ```r
    if(y < 0 && debug){
      message("y is negative")
    }

    if(y == 0){
      if(x > 0){
        log(x)
      }else{
        message("x is negative or zero")
      }
    }else{
      y^x
    }
    ```
    for long code lines:
    ```r
    long_function_name <- function(a = "a long argument",
                                   b = "another argument",
                                   c = "another long argument") {
      # As usual code is indented by two spaces.
      y <- a * b + c
    }
    ```

# Tricks
* use `paste0()` instead of `paste(..., sep = "")`
* use `message()` inside a function instead of `cat()` or `print()`!
* `invisible()`: Return a (temporarily) invisible copy of an object, used in plot function
* `missing()`: check if an arguments is missing
* Don't want to pass `...`-arguments to a function? Solution: use a wrapper function, where the args after `...` are the args that you don't want to have in the function. e.g.:

    ```{r}
    lPoints <- function(..., log, axes, frame.plot, panel.first, panel.last) {
      points(...)
    }
    ```
* `unname()`
* Reset the plot parameters to their default values
    ```r
    op <- par(no.readonly=TRUE)
    # plot...
    par(op)
    ```
## Loops
* Use `seq_along(x)` to protect against instances where `x` is empty:
    ```r
    for(i in seq_along(x)){
        doThatThing(i)
    } 
    ```
* Use `apply()`, `lapply()`, `Mapply()`, `outer()`, `Reduce()`, `Filter()`, `Map()`, `Negate()`, `Position()`, `replicate()`, etc. when possible

# Keeping track of the processing

The function `getArgs()` when put inside a method captures the method name, its argument names and the values passed to the arguments. Therefore, it is possible to keep track of the processing applied to the GPR data by storing the captured information into the `@proc` slot. The adopted notations is:

```r
functionName//arg1=val1+arg2=val2+arg3=val3
```
The method must have as first argument an object of the class `GPR`. Here an example:

```r
setMethod("dcshift", "GPR", function(x, u, FUN = mean){
    shift <- matrix(apply(x[u,],2, FUN), nrow = nrow(x), 
                    ncol=ncol(x), byrow = TRUE)
    x <-  x - shift
    # funName <- getFunName(FUN)
    # proc(x) <- getArgs(addArgs = c('FUN' = getFunName(FUN)))
    proc(x) <- getArgs()
    # proc(x) <- paste0("dcshift>u=", head(u,1),":",tail(u,1), "+", 
                      # "FUN=",funName)
    return(x)
  } 
)
```

To insert "manually" an additional processing step, use the function `addArg()` (but normally you don't need it):

```r
proc(x) <- getArgs( addArgs = list('arg10' = val10, 'arg11' = val11))
```

For example:
```r
proc(x) <- getArgs( addArgs = list('eigenvalues' = 1:10, 'w' = 30.4))
```


# Documentation

## Functions

### Minimal documentation

```r
#' Title
#'
#' Description
#'
#' Details
#' @param parameter1 [\code{character(1)}]\cr
#'                   Description parameter1
#'                   Default is 1.
#' @param parameter2 [\code{numeric}] \cr
#'                   Description parameter2
#'                   Default is 100.100.
#' @return A nice value
#' examples
#' sum(1:10)
#' sum(.Machine$integer.max, 1L)
#' \dontrun{
#' sum("a")
#' }
myFunction <- function(..., na.rm = TRUE){}
```

### Arguments

Adapted from [rdatsci Style-Guide](https://github.com/rdatsci/PackagesInfo/wiki/R-Style-Guide)

A scalar integer parameter
```r
#' @param n [\code{integer(1)}]\cr
#'          My argument.
#'          Default is 1.
```

An integer vector of arbitrary size
```r
#' @param x [\code{integer}]\cr
#'   The vector.
```

An S3 object of a class you defined in the same package.
```r
#' @param obj [\code{GPR-class}]\cr
#'            An object of the class GPR.
```

Data type for returned object.
```r
#' @return [\code{integer(1)}]\cr
#'   Returns the length of the vector.
```


|spoken type         |defined length                       | undefined length        |typeof      |storage.mode |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|logical vector      |[\code{logical(n)}]                  | [\code{logical}]     |logical     |logical      |
|integer vector      |[\code{integer(n)}]                  | [\code{integer}]     |integer     |integer      |
|numeric vector      |[\code{numeric(n)}]                  | [\code{numeric}]     |double      |double       |
|complex vector      |[\code{numeric(n)}]                  | [\code{numeric}]     |complex     |complex      |
|character vector    |[\code{numeric(n)}]                  | [\code{numeric}]     |character   |character    |
|raw vector          |[\code{raw(n)}]                      | [\code{raw}]     |raw         |raw          |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|factor              |??                                   |??     |integer     |integer      |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|undefined matrix    |[\code{matrix(m,n)}]                 | [\code{matrix}]     |integer     |integer      |
|logical matrix      |[\code{logical matrix(m,n)}]         | [\code{logical matrix}] |logical     |logical      |
|numeric matrix      |[\code{numeric matrix(m,n)}]         | [\code{numeric matrix}] |double      |double       |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|undefined array     |[\code{array(n1,n2,n3,...)}]         | [\code{array}]     |integer     |integer      |
|logical array       |[\code{logical array(n1,n2,n3,...)}] | [\code{logical array}] |logical     |logical      |
|numeric array       |[\code{numeric array(n1,n2,n3,...)}] | [\code{numeric array}] |double      |double       |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|list                |[\code{list(n)}]                     |[\code{list}]         |list        |list         |
|pairlist            |??                                   |??    |pairlist    |pairlist     |
|--------------------|-------------------------------------|----------------------|------------|-------------|
|data frame          |[\code{data.frame(m,n)}]             |[\code{data.frame}]        |list        |list         |
|formula             |-                                    |[\code{formula}]        |language    |language     |
|expression          |-                                    |[\code{expression}]  |expression  |expression   |
|function            |-                                    |[\code{function}]        |language    |language     |



R has 6 (although we will not discuss the raw class for this workshop) atomic vector types ([source](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)).
- character
- numeric (real or decimal)
- integer
- logical
- complex
- raw

R has many data structures. These include ([source](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)).
- atomic vector
- list
- matrix
- data frame
- factors

Object class/type [source](https://stackoverflow.com/questions/8855589/a-comprehensive-survey-of-the-types-of-things-in-r-mode-and-class-and-type):

|spoken type         |class       |mode        |typeof      |storage.mode |
|--------------------|------------|------------|------------|-------------|
|logical vector      |logical     |logical     |logical     |logical      |
|integer vector      |integer     |numeric     |integer     |integer      |
|numeric vector      |numeric     |numeric     |double      |double       |
|complex vector      |complex     |complex     |complex     |complex      |
|character vector    |character   |character   |character   |character    |
|raw vector          |raw         |raw         |raw         |raw          |
|factor              |factor      |numeric     |integer     |integer      |
|logical matrix      |matrix      |logical     |logical     |logical      |
|numeric matrix      |matrix      |numeric     |double      |double       |
|logical array       |array       |logical     |logical     |logical      |
|numeric array       |array       |numeric     |double      |double       |
|list                |list        |list        |list        |list         |
|pairlist            |pairlist    |pairlist    |pairlist    |pairlist     |
|data frame          |data.frame  |list        |list        |list         |
|closure function    |function    |function    |closure     |function     |
|primitive function  |function    |function    |builtin     |function     |
|special function    |function    |function    |special     |function     |
|environment         |environment |environment |environment |environment  |
|null                |NULL        |NULL        |NULL        |NULL         |
|formula             |formula     |call        |language    |language     |
|expression          |expression  |expression  |expression  |expression   |
|call                |call        |call        |language    |language     |
|name                |name        |name        |symbol      |symbol       |
|paren in expression |(           |(           |language    |language     |
|brace in expression |{           |call        |language    |language     |
|S3 lm object        |lm          |list        |list        |list         |
|S4 dummy object     |dummy       |S4          |S4          |S4           |
|external pointer    |externalptr |externalptr |externalptr |externalptr  |

* `vector`: 1D data of any type. If the type is defined, use 
    - `numeric` (e.g., `numeric(1)`, `numeric(n)`, `numeric`)
    - `integer`
    - `character` 
    - `logical`
    - `complex` (imaginary)
    - `factors`
* matrix (two-dimensional data)
    - `numeric` (e.g., `numeric(2,2)`, `numeric(n,m)`, `numeric`)
    - `integer`
    - `character` 
    - `logical`
    - `complex` (imaginary)
    - `factors`
- `list`
- `matrix`
- `array`
- `ANY`

## Class

```r
#' Class Title
#' 
#' Description: An S4 class to represent a ground-penetrating radar (GPR) data.
#'
#' Details concerning the class = TODO
#' @slot version [\code{character(1)}]\cr
#'               version of RGPR
#' @slot data [\code{matrix(m,n)}]
#'            Matrix whose columns correspond to GPR traces 
#' @name GPR-class
#' @rdname GPR-class
#' @export
setClass(
  Class="GPR", 
  ...
```

## S4 Method & Generic

### Generic

```r
#' @name CMPAnalysis
#' @rdname CMPAnalysis-methods
#' @exportMethod CMPAnalysis
setGenericVerif("CMPAnalysis", function(x, method = c("semblance", 
               "winsemblance", "wincoherence", "wincoherence2"), v = NULL, 
               asep = NULL, w = NULL) standardGeneric("CMPAnalysis"))
```               
      
### Method
```r
#' Common mid-point (CMP) analysis
#' 
#' either use 'rec' and 'trans' to compute the distance between the antennas
#' or give the distance between the antennas (asep)
#' or seq(x@antsep, by = x@dx, length.out = length(x))
#'
#' Details...
#' @param x [\code{GPR-class}]\cr
#'          An object of the class \code{GPR}
#' @param method A length-one character vector 
#' @rdname CMPAnalysis-methods
#' @aliases CMPAnalysis,GPR-method
#' @export
setMethod("CMPAnalysis", "GPR", function(x, method = c("semblance", 
                                         "winsemblance",   "wincoherence", 
                                         "wincoherence2"), v = NULL, 
                                         asep = NULL, w = NULL){
  ...
```

### Aliases

```r
#' Basic arithmetical functions
#'
#' 
#' @param e1 An object of the class RGPR.
#' @param e2 An object of the class RGPR.
#' @examples
#' data(frenkeLine00)
#' A <- exp(frenkeLine00)
#' B <- A + frenkeLine00
#' @rdname Arith-methods
#' @aliases Arith,GPR,ANY-method
setMethod(
  f= "Arith",
  signature=c(e1="GPR",e2="ANY"), 
  definition=.GPR.arith
)

#' @name Arith
#' @rdname Arith-methods
#' @aliases Arith,GPR,GPR-method
setMethod(
  f= "Arith",
  signature=c(e1="GPR",e2="GPR"), 
  definition=.GPR.arith
)
#' @name Arith
#' @rdname Arith-methods
#' @aliases Arith,ANY,GPR-method
setMethod(
  f= "Arith",
  signature=c(e1="ANY",e2="GPR"), 
  definition=.GPR.arith
)
```
