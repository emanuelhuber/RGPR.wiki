```r
setClass(
  Class = "GPRvirtual",
  contains = "VIRTUAL",
  slots = c(
    version      = "character",  # class version
    name         = "character",  # data name
    desc         = "character",  # data description
    date         = "character",  # survey date (format %Y-%m-%d)
    path         = "character",  # data filepath
    surveymode   = "character",  # survey mode (reflection/CMP)
    data         = "array",      # 
    pos          = "numeric",    # trace position
    time0        = "numeric",    # time-zero (first air-wave arrival)
    time         = "numeric",    # time of the trace recording
    fid          = "character",  # fiducial marks/markers
    ann          = "character",  # annotation (e.g. intersections)
    coord        = "matrix",     # trace coordinates (x,y,z)
    rec          = "matrix",     # receiver coordinates (x,y,z)
    trans        = "matrix",     # transmitter coordinates (x,y,z)
    coordref     = "numeric",    # coordinates references
    freq         = "numeric",    # antenna frequency
    antsep       = "numeric",    # antenna separation
    v            = "numeric",    # depth/time position (vertical)

    zunit    = "character",  # time/depth unit
    xunit      = "character",  # spatial unit
    crs          = "character",  # coordinate reference system of coord
    proc         = "character",  # processing steps
    vel          = "list",       # velocity model
    delineations = "list",       # delineations
    hd           = "list"        # data from header file/meta-data
  )
)
```