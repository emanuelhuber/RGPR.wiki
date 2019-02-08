**Class `GPRvirtual`**

```r
setClass(
  Class = "GPRvirtual",
  contains = "VIRTUAL",
  slots = c(
    version      = "character",  # class version
    name         = "character",  # data name
    desc         = "character",  # data description
    date         = "character",  # survey date (format %Y-%m-%d)
    path         = "character",  # data file path
    surveymode   = "character",  # survey mode (reflection/CMP)
    freq         = "numeric",    # antenna frequency
    
    data         = "array",      # 
    
    spunit       = "character",  # spatial unit
    crs          = "character",  # coordinate reference system of @coord
    # ? coordref = "numeric",    # coordinates references
    
    v            = "numeric",    # depth/time position (vertical)
    vunit        = "character",  # time/depth unit

    vel          = "function",   # velocity model (function of x, y, z)

    proc         = "list",       # processing steps
    delineations = "list",       # delineations
    hd           = "list"        # data from header file/meta-data
  )
)
```

**Class `GPR`**

```r
setClass(
  Class = "GPR",
  contains = "GPRvirtual"
  
    pos          = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    antsep       = "numeric",    # antenna separation
    fid          = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)

)
```

**Class `GPRstack`**

```r
setClass(
  Class = "GPRstack",
  contains = "GPRvirtual"

    pos          = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    antsep       = "numeric",    # antenna separation
    fid          = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
  
)
```

**Class `GPRcube`**

```r
setClass(
  Class = "GPRcube",
  contains = "GPRstack",
  slots = c(

    xpos         = "numeric",    # trace position along x-axis
    ypos         = "numeric",    # trace position along y-axis
    time0        = "matrix",     # time-zero (first air-wave arrival)
    time         = "matrix",     # time of the trace recording
    antsep       = "matrix",     # antenna separation
    fid          = "matrix",     # mode = character, fiducial marks/markers
    ann          = "matrix",     # mode = character, annotation (e.g. intersections)
    
    coord        = "numeric",    # coordinate grid corner (x,y,z)
    transf       = "numeric",    # affine transformation parameters (or @rot??)    
  )
)
```
affine transformation parameters: check [here](https://cran.r-project.org/web/packages/stars/vignettes/data_model.html)