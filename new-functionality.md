## Recent functions for the class `GPRsurvey`

     # 1. create an object of the class GPRsurvey
     SU <- GPRsurvey(LINES)
     
     # function "linkCoordFid" relates FIDs to trace position (x,y,z) !!!
     fids <- linkCoordFid(y = SU, xyz = TO[, c("E", "N", "Z")], pcode = TO$PCODE)
     which(sapply(fids, is.null))
     
     SU <- interpPos( SU , fids , r = r)
     
     plot(SU)
     
     SUr <- reverse(SU, id = c("YLINE01" , "YLINE30"))
     
     plot(SUr)