# Variables / objects
* empty slot should have length 0: `length(object@mySlot) = 0`. Therefore, use: 
    + `character(0)` (instead of `""`, because `length("") = 1`),
    + `matrix(ncol = 0, nrow = 0)`,
    + `numeric(0)`,
    + `integer(0)`,
    + `list()`

## Naming:
* `myVariableName`
* variable names should be nouns
* `fPath` (instead of filePath, fileName, filename, path)

# Functions
* don't repeat yourself
* keep functions as simple as possible (generally each function does one thing)
* each function should either returns an object, or has a side-effect
* processing functions should return the processed object in the same format (such that the processing functions could be combined in a pipeline)

## Naming
* `doThatThing()`
* function name should be a verb
* Favour explicit, lengthy names, over short, implicit, names
* Make sure that function families are identified by a common prefix, not a common suffix.
* private function starts with a dot. Example: `.myPrivateFunction()`.
## S4
* with generic method: use exactly the same arguments as the existing methods. To know the arguments of a method use `args(myMethod)`.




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
* for functions in time domain, use either the number of points or the time
* `return()` Only use `return()` for early returns. Otherwise rely on R to return the result of the last evaluated expression.
* Miscenallenous
    + use `paste0()` instead of `paste(..., sep = "")`
    + use `message()` inside a function instead of `cat()` or `print()`!
  
# Tricks
* `invisible()`: Return a (temporarily) invisible copy of an object, used in plot function
* `missing()`: check if an arguments is missing
* Don't want to pass `...`-arguments to a function? Solution: use a wrapper function, where the args after `...` are the args that you don't want to have in the function. e.g.:

    ```{r}
    lPoints <- function(..., log, axes, frame.plot, panel.first, panel.last) {
      points(...)
    }
    ```
* `unname()`

## Loops
* Use `seq_along(x)` to protect against instances where `x` is empty:
    ```{r}
    for(i in seq_along(x)){
        doThatThing(i)
    } 
    ```
* Use `apply()`, `lapply()`, `Mapply()`, `outer()`, `Reduce()`, `Filter()`, `Map()`, `Negate()`, `Position()`, `replicate()`, etc. when possible