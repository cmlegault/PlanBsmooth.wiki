The function RunRetro has been added to PlanBsmooth. It conducts the standard retrospective analysis for the predicted biomass index, including calculation of Mohn's rho. It also provides a retrospective analysis of the estimated multiplier. This requires computing the multiplier from years previous to the terminal year and allows examination of how stable the estimate of the multiplier is over time.   

To use the function specifying all defaults
`gbcod.retro <- RunRetro(dat = gbcod.avg,  `  
`od =".\\",  `  
`my.title = "",`  
`terminal.year = NA,`  
`nyears = 33,`  
`loess.span = NA,`  
`npeels = 7,`  
`saveretroplot = FALSE,`  
`showplots = TRUE,`  
`nameplots = "")  `  

The function returns a list that includes the biomass index values and Mohn's rho along with the two plots.