```r
setClass(
  Class = "GPRvirtual",
  contains = "VIRTUAL",
  slots = c(
    version      = "character",  # class version
    data         = "ANY",        # 
    z            = "numeric",    # depth/time position
    x            = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    fid          = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
    coordref     = "numeric",    # coordinates references
    freq         = "numeric",    # antenna frequency
    dz           = "numeric",    # time/depth sampling
    dx           = "numeric",    # spatial trace sampling
    antsep       = "numeric",    # antenna separation
    name         = "character",  # data name
    description  = "character",  # data description
    filepath     = "character",  # data filepath
    zunit    = "character",  # time/depth unit
    xunit      = "character",  # spatial unit
    surveymode   = "character",  # survey mode (reflection/CMP)
    date         = "character",  # survey date (format %Y-%m-%d)
    crs          = "character",  # coordinate reference system of coord
    proc         = "character",  # processing steps
    vel          = "list",       # velocity model
    delineations = "list",       # delineations
    hd           = "list"        # data from header file/meta-data
  )
)
```