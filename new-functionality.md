## Recent functions for the class `GPRsurvey`

     # 1. create an object of the class GPRsurvey
     SU <- GPRsurvey(LINES)
     
     # 2. "linkCoordFid()" relates FIDs to trace position (x,y,z)
     fids <- linkCoordFid(y = SU, xyz = TO[, c("E", "N", "Z")], pcode = TO$PCODE)
     which(sapply(fids, is.null))     # test it worked well
     
     # 3. interpolate trace positions
     SU <- interpPos( SU , fids , r = r)
     
     # 4. reverse the GPR lines s.t. they are all oriented in the same direction
     SUr <- reverse(SU)
     
     # 5. compare
     plot(SU)
     plot(SUr)

     # 6. you can also only reverse some specific lines
     SUr <- reverse(SU, id = c("YLINE01" , "YLINE30"))
     SUr <- reverse(SU, id = seq(1, 30, by = 2))
     SUr <- reverse(SU, id = c("YLINE01" , "YLINE30"))
     
     plot(SUr)