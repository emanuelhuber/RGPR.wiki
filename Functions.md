# RGPR
## Reading/writing
* `readGPR()` format DT1 (Sensors&Software), rds (R-format)

## Plot
* `plot()`:
   * `type = "raster"` 
   * `type = "wiggles"`
* `plot3D()`
* `plotAmpl()`

## Analysis
* `getAmpl()`
* `spec()`
   * `type = "f-x"`
   * `type = "f-k"`

## Processing
* DC-shift: `dcshift()`
* First wave breaks: `firstBreack()`
* Dewow: `dewow()`, methods=
   * `method = "MAD"`
   * `method = "Gaussian"`
* 1D filter:
   * median filter: `medianFilter1D()'
   * Hampel filter (MAD filter): `hampelFilter()'
* 1D scaling functions (gain): `gain()`
   * `method = "power"`
   * `method = "exp"`
   * `method = "agc"`
* 2D filter: `medianFilter`
* value rescaling/cliping/normalisation:
   * `clip()`
   * `gammaCorrection()`
   * `rmsScaling()`
* Frequency filters:
   * `freqFilter()`
   * `fkFilter()`
   * `rotatePhase()`
* Deconvolution: `deconvolution()`
   * `method = spiking`
   * `method = wavelet`
   * `method = mixed-phase`
* Trace/Profil editing
   * `reverse()`
   * `upsample()`
   * `traceShift()`

## Miscellaneous
### Mathematics
* Operations `+`, `-`, `*`, `/`, `^`
* `max()`, `min()`, `mean()`, `median()`, `summary()`, `range()`, `abs()`, `sign()`, `sqrt()`, `ceiling()`, ...
### Matrix
* `length()`, `nrow()`, `ncol()`, `dim()`
### Coercion
* `as.matrix()`
* `as.numeric()`
* `as.double()`
* `as.list()`
* `as.SpatialLines()`
* `as.SpatialPoints()`


## Interpretation/delineation

## Export function

# RGPRsurvey
# Reading/writing

# Plot