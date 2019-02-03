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
    
    pos          = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    fid          = "character",  # fiducial marks/markers
    antsep       = "numeric",    # antenna separation
    ann          = "character",  # annotation (e.g. intersections)
    
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
    spunit       = "character",  # spatial unit
    crs          = "character",  # coordinate reference system of @coord
    # ? coordref = "numeric",    # coordinates references
    
    v            = "numeric",    # depth/time position (vertical)
    vunit        = "character",  # time/depth unit

    proc         = "list",       # processing steps
    vel          = "function",   # velocity model (function of x, y, z)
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
  # slots = c(data = "matrix") class matrix = array
)
```

**Class `GPRstack`**

```r
setClass(
  Class = "GPRstack",
  contains = "GPRvirtual",
  # slots = c( data = "array")
)
```