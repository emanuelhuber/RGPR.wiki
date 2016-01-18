# RGPR
## Reading/writing/export
* `readGPR()`: format DT1 (Sensors&Software), rds (R-format)
* `writeGPR()`: format DT1 (Sensors&Software), rds (R-format)
* `exportPDF()`
* `exportDelineations()`
* `exportFID()`: ASCII-file
* `exportCoord()`: output either SpatialLines or SpatialPoints
* `exportProc()`: ASCII-file

## Plot
* `plot()`:
   * `type = "raster"` 
   * `type = "wiggles"`
* `plot3D()`
* `plotAmpl()`
* `plotDelineations()`, `identifyDelineation()`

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
   * 1D `freqFilter()`
   * 2D `fkFilter()`
   * `rotatePhase()`
* Deconvolution: `deconvolution()`
   * `method = spiking`
   * `method = wavelet`
   * `method = mixed-phase`
* Trace/Profil editing
   * `reverse()`
   * `upsample()`
   * `traceShift()`
* Migration: `migration` (only static migration for the moment)


## Delineations (interpretation)
* `delineate()`
* `addDelineation()`
* `rmDelineations()`
* `delineations()`
* `showDelineations()`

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
### Trace positions
* `interpTraces()`


## Interpretation/delineation

## Export function

# RGPRsurvey
# Reading/writing

# Plot