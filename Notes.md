SVD decomposition and eigen-images

```r
# reconstruction
D <- diag(ysvd$d)

# Next we reconstruct the image using only the first singular value.
D1 <- D
D1[2:nrow(D1),] <- 0
y_1D <- ysvd$u %*% D1 %*% t(ysvd$v)
```