## Recent functions for the class `GPRsurvey`

     # 1. create an object of the class GPRsurvey
     SU <- GPRsurvey(LINES)
     
     # 2. "linkCoordFid()" relates FIDs to trace position (x,y,z)
     fids <- linkCoordFid(y = SU, xyz = TO[, c("E", "N", "Z")], pcode = TO$PCODE)
     which(sapply(fids, is.null))     # test it worked well
     
     # 3. interpolate trace positions
     SU <- interpPos( SU , fids , r = r)
     plot(SU)
     
     # 4. reverse the GPR lines s.t. they are all oriented in the same direction
     SUr <- reverse(SU)
     plot(SUr)
     # you can also only reverse some specific lines
     # SUr <- reverse(SU, id = c("YLINE01" , "YLINE30"))
     # SUr <- reverse(SU, id = seq(1, 30, by = 2))

     # 5. rotate survey
     SUrot <- rotate(SUr, alpha = pi/75)
     plot(SUrot)

     # 6. you can also only reverse some specific lines
     SUr <- reverse(SU, id = c("YLINE01" , "YLINE30"))
     SUr <- reverse(SU, id = seq(1, 30, by = 2))

     # 6. sequentially apply processing step on an object of the class GPRsurvey
     prc <- list("gain"    = list(type = "agc", w = 10),
                 "dewow"   = list(type = "Gaussian", w = 15),
                 "fFilter" = list(f = c(10, 40, 150, 200), type = "bandpass",
                                  plotSpec = FALSE))
     SUr1 <- RGPR::papply(SUr, prc) 