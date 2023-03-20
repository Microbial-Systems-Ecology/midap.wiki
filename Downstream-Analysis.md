# Single cell growth rate based on cell area

***


## Code snippet in R
### to compute the single cell growth rate [1/h], the respective RMSD, and the cell area [µm2]


>     growthRate_from_area <- function(csv, min_image_number) { 
>         trackID <- unique(csv$trackID)
>         growth <- data.frame(trackID = numeric(),
>                              growth_rate_perHour = numeric(),
>                              no._of_images = numeric(),
>                              growth_RMSD = numeric(),
>                              stringsAsFactors = FALSE)
>         k <- 1
>         
>         for (ID in trackID) {
>           area_trackID <- csv[csv$trackID==ID, 'area'] # area in number of pixel
>           area_trackID <- area_trackID * pixel_size^2 # area in µm^2 (conversion from Olympus microscope)
>           time_trackID <- csv[csv$trackID==ID, 'frame']
>           
>           #### Add any filters appropriate to your data ####
>           # e.g. filter out cells of less than a minimal area, ....
>           
>           lin_regression <- lm(log2(area_trackID) ~ time_trackID) # log2 because expon growth assumed
>           growth_intercept <- lin_regression$coefficients[1]
>           growth_slope <- lin_regression$coefficients[2]
>           #growth_MSE <- mean(lin_regression$residuals)^2 # mean squared error, in µm^4
>           growth_RMSD <- sqrt(mean(lin_regression$residuals)^2) # Root-mean-square deviation (RMSD), in µm^2
>           
>           names(growth_slope) <- NULL # remove header
>           growth_slope <- 60*growth_slope/time_between_images_in_min # divide by the time between pictures to get the correct growth rate [unit: per     minute], multiply by 60 to have [unit: per hour]
>           growth_slope <- round(x = growth_slope, digits = 2) # round to 2 decimal digits
>           
>           growth[k,1] <- ID
>           growth[k,2] <- growth_slope
>           growth[k,3] <- length(time_trackID)
>           growth[k,4] <- growth_RMSD
>           k <-  k + 1
>         }
>          
>         # Remove cells without calculable growth rate, if desired
>         print(paste0('Total number of detected cells: ', nrow(growth)))
>         growth <- growth[ !is.na(growth$growth_rate_perHour), ] # remove cells without calculatable growth rate from count
>         print(paste0('Number of tracked cells for which a growth rate was computed: ', nrow(growth)))
>    
>         # Remove cells which were computed to have a negative growth rate:
>         growth <- growth[ growth[,2] = 0, ]
>         print(paste0('Number of cells after removing cells which showed a negative growth rate: ', nrow(growth)))
>    
>         # Recommended filter: Remove cells that could be tracked less then X frames
>         growth <- growth[ growth[,3] = min_image_number, ]
>         print(paste0('Number of cells after removing cells which were captured on less than ', min_image_number ,' images: ', nrow(growth)))   
>    
>         area_in_µm2 <- csv$area * pixel_size^2 
>         area_in_µm2 <- round(x = area_in_µm2, digits = 2) # round to 2 decimal digits
>    
>         ### Results: growth$growth_rate_perHour, growth$growth_RMSD, area_in_µm2
>     }

