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
    mode         = "character",  # survey mode (reflection/CMP)
    freq         = "numeric",    # antenna frequency
    
    data         = "array",      # 
    
    spunit       = "character",  # spatial unit
    crs          = "character",  # coordinate reference system of @coord
    # ? coordref = "numeric",    # coordinates references
    
    z            = "numeric",    # depth/time position (vertical)
    zunit        = "character",  # time/depth unit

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

  slots = c(  
    #x            = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    antsep       = "numeric",    # antenna separation
    fid          = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
  )
)
```

**Class `GPRstack`**

```r
setClass(
  Class = "GPRstack",
  contains = "GPR"
  slots = c(
    formula  = "expression" # or "function" GPR = a*GPR1 + b*GPR2 + c*GPR3 + ....
  )
)
```

**Class `GPRcube`**

```r
setClass(
  Class = "GPRcube",
  contains = "GPRvirtual",
  slots = c(

    x            = "numeric",    # trace position along x-axis
    y            = "numeric",    # trace position along y-axis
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


**Class `GPRslice`**

```r
setClass(
  Class = "GPRslice",
  contains = "GPRcube"
)
```

**Class GPRsurvey**

```r
setClass(
  Class="GPRsurvey",  
  slots=c(
    version = "character",     # version of the class
    filepaths = "character",     # filepath of the GPR data
    names = "character",      # names of the GPR profiles
    descriptions = "character",  # descriptions of the GPR profiles
    freqs = "numeric",       # frequencies of the GPR profiles
    lengths = "numeric",      # length in metres of the GPR profiles = [n]
    surveymodes ="character",  # survey mode (reflection/CMP)
    dates ="character",      # dates  of the GPR profiles
    antseps ="numeric",      # antenna separation of the GPR profiles
    posunit = "character",    # position units 
    crs ="character",      # coordinates reference system
    coordref="numeric",      # reference position
    coords="list",        # (x,y,z) coordinates for each profiles
    intersections="list",    # (x,y) position of the profile intersections
    fids="list"          # fiducials of the GPR profiles
  )
)

```