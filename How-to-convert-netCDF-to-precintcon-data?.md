```R
library(ncdf4)

#
#
#
df2precintcon <- function(df) {
  
  result <- data.frame(year = c(), month = c(), 
                       day1  = c(), day2  = c(), day3  = c(), day4  = c(), day5  = c(), 
                       day6  = c(), day7  = c(), day8  = c(), day9  = c(), day10 = c(), 
                       day11 = c(), day12 = c(), day13 = c(), day14 = c(), day15 = c(), 
                       day16 = c(), day17 = c(), day18 = c(), day19 = c(), day20 = c(), 
                       day21 = c(), day22 = c(), day23 = c(), day24 = c(), day25 = c(), 
                       day26 = c(), day27 = c(), day28 = c(), day29 = c(), day30 = c(), 
                       day31 = c())
  
  for (y in min(unique(df$year)):max(unique(df$year))) {
    
    if (!all(is.na(df$precipitation[df$year == y]))) {
      
      for (m in 1:12) {
        
        precip <- df$precipitation[df$year == y & df$month == m]
        
        precip <- c(precip, rep(NA, 31 - length(precip)))
        
        row <- as.data.frame(matrix(precip, nrow = 1))
        
        result <- rbind(result, cbind(data.frame(year = y, month = m), row))
      }
    }
  }
  
  years <- unique(result$year)
  
  years <- setdiff(min(years):max(years), years)
  
  if (length(years) > 0)
    for (y in years)
      for (m in 1:12)
        result <- rbind(result, cbind(data.frame(year = y, month = m), as.data.frame(matrix(rep(NA, 31), nrow = 1))))
  
  result <- result[order(result$year, result$month),]
  
  colnames(result) <- c("year", "month", paste("day", 1:31, sep = ""))
  
  result
}

#
# Loading file
#
nc <- nc_open("../../Downloads/sa24.daily.2.5.1940-2012.nc")

#
# Creating date data.frame
#
startDate <- as.Date("1940-01-01")

days <- seq(startDate, startDate + (length(nc$dim$time$vals) - 1), by = "days")

rm(startDate)

dates.list <- lapply(as.list(days), 
       FUN = function(d) 
         data.frame(
           day = as.numeric(format(d, "%d")), 
           month = as.numeric(format(d, "%m")), 
           year = as.numeric(format(d, "%Y"))))

rm(days)

dates <- do.call(rbind.data.frame, dates.list)

rm(dates.list)

#
# Converting NetCDF to precintcon
#
for (lon in 1:length(nc$var$precip$dim[[1]]$vals))
  
  for (lat in 1:length(nc$var$precip$dim[[2]]$vals)) {
    
    precip <- ncvar_get(nc, "precip", 
                        start = c(lon, lat, 1),
                        count = c(1, 1, length(nc$var$precip$dim[[3]]$vals)))
    
    if (sum(is.na(precip)) != length(nc$dim$time$vals)) { # checking if dataset has only null values
      
      lon.val  <- nc$var$precip$dim[[1]]$vals[lon]
      
      lon.name <- paste(format(abs(lon.val), nsmall = 1), ifelse(lon.val < 0, "W", "E"), sep = "")
      
      lon.name <- paste(ifelse(abs(lon.val) < 10, "0", ""), lon.name, sep = "")
      
      lat.val  <- nc$var$precip$dim[[2]]$vals[lat]
      
      lat.name <- paste(format(abs(lat.val), nsmall = 1), ifelse(lat.val < 0, "S", "N"), sep = "")
      
      lat.name <- paste(ifelse(abs(lat.val) < 10, "0", ""), lat.name, sep = "")
      
      result <- df2precintcon(cbind(dates, data.frame(precipitation = precip)))
      
      file.name <- paste(lat.name, "_", lon.name, "_", min(result$year), "_", max(result$year), ".csv", sep = "")
      
      write.table(result, paste("/home/lucas/precintcon/", file.name, sep = ""), sep = ";", row.names = F, col.names = T, dec = ",", na = "")
    }
  }
```