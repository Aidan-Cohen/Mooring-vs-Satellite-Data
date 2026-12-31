co2 stuff
================
aidan
2024-02-26

``` r
library(anytime)
```

\#read in

``` r
productivity <- read.csv("erdMH1ppmday_e932_d45d_c762.csv") #this is the satellite data
chlorophyll <- read.csv("erdMWchlamday_58e3_26c5_ddc8.csv") 
SST <- read.csv("erdMWsstdmday_acd4_b7fc_ab88.csv")

mooring <- read.csv("mooring2010-2023_CCE1_122W_33N.csv") #in situ mooring date

#how well do mooring and satellite data match??
```

``` r
chlorophyll$time <- anytime(chlorophyll$time) #anytime - allows us to manipulate dates and times that WE WANT

chlorophyll <- chlorophyll[-1,] #takes off the first row

chlorophyll$time <- as.POSIXct(chlorophyll$time, format = "%Y/%m/%d %H:%M:%S") 


jan_sat <- subset(chlorophyll, format(time, "%m") == "01")

jan_sat <- as.numeric(jan_sat$chlorophyll)

jan_sat <- data.frame(jan_sat)
str(jan_sat)
```

    ## 'data.frame':    15 obs. of  1 variable:
    ##  $ jan_sat: num  0.887 0.365 0.205 0.411 0.722 ...

``` r
jan_sat$pCO2 <- -101.3*jan_sat+354.78
```

``` r
#format into a date that R can use
jan_moor <- as.Date(mooring$Date)
jan_moor <- data.frame(jan_moor)
mooring$Date <- as.Date(mooring$Date, format = "%m/%d/%Y")

#subsetting the data, only every day of the 16th of january
jan_moor <- subset(mooring, format(Date, "%m") == "01" & format(Date, "%d") == "16")
jan_moor <- data.frame(jan_moor)

#takes a random sample?
jan_moor <- jan_moor[sample(nrow(jan_moor), 15), ]

#combines pCO2 data to make bigger dataframe
combined <- data.frame(jan_moor$xCO2..SW..wet...umol.mol., jan_sat$pCO2)

#lM, summary, anova, assumptions
names(combined)
```

    ## [1] "jan_moor.xCO2..SW..wet...umol.mol." "jan_sat"

``` r
compare <- lm(jan_moor.xCO2..SW..wet...umol.mol. ~ jan_sat, data = combined)
summary(compare)
```

    ## 
    ## Call:
    ## lm(formula = jan_moor.xCO2..SW..wet...umol.mol. ~ jan_sat, data = combined)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -23.021  -6.129  -1.728  10.424  20.113 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) 152.9864    49.3300   3.101 0.008426 ** 
    ## jan_sat       0.6978     0.1583   4.409 0.000706 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 12.7 on 13 degrees of freedom
    ## Multiple R-squared:  0.5992, Adjusted R-squared:  0.5684 
    ## F-statistic: 19.44 on 1 and 13 DF,  p-value: 0.0007059

``` r
anova_test <- aov(jan_moor.xCO2..SW..wet...umol.mol.~ jan_sat, data = combined)
anova(anova_test)
```

    ## Analysis of Variance Table
    ## 
    ## Response: jan_moor.xCO2..SW..wet...umol.mol.
    ##           Df Sum Sq Mean Sq F value    Pr(>F)    
    ## jan_sat    1 3135.9 3135.87  19.439 0.0007059 ***
    ## Residuals 13 2097.1  161.32                      
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r
plot(combined$jan_moor.xCO2..SW..wet...umol.mol., combined$jan_sat, )
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

\#deletes columns

``` r
productivity <- productivity[-c(1:4)]
chlorophyll <- chlorophyll[-c(1:4)]
SST <- SST[-c(1:4)]
```

\#deletes first row

``` r
productivity <- productivity[!productivity$productivity == "mg C m-2 day-1", ]
chlorophyll <- chlorophyll[!chlorophyll$chlorophyll == "mg m-3", ]
SST <- SST[!SST$sst == "degree_C", ]
```

\#have to make it a dataframe

``` r
productivity <- data.frame(productivity)
chlorophyll <- data.frame(chlorophyll)
SST <- data.frame(SST)
```

\#getting rid of NaN

``` r
productivity <- productivity[!productivity$productivity == "NaN", ]
chlorophyll <- chlorophyll[!chlorophyll$chlorophyll == "NaN", ]
SST <- SST[!SST$SST == "NaN", ]
```

\#have to make it a dataframe again…

``` r
productivity <- data.frame(productivity)
chlorophyll <- data.frame(chlorophyll)
SST <- data.frame(SST)
```

\#need to make as type numeric for some reason.

``` r
productivity$productivity <- as.numeric(productivity$productivity)
chlorophyll$chlorophyll <- as.numeric(chlorophyll$chlorophyll)
SST$SST <- as.numeric(SST$SST)
```

\#taking out only january and december cases

``` r
dec_rows <- c(14, 26, 38, 50, 62, 74, 86, 98, 110, 122, 133, 145, 157, 168)
dec_chlorophyll <- chlorophyll[dec_rows, ]

jan_rows <- c(1, 15, 27, 39, 51, 63, 75, 87, 99, 111, 123, 134, 146, 158, 169)
jan_chlorophyll <- chlorophyll[jan_rows, ]

dec_chlorophyll <- data.frame(dec_chlorophyll)

jan_chlorophyll <- data.frame(jan_chlorophyll)

jan_dec <- data.frame(chlorophyll = c(dec_chlorophyll$dec_chlorophyll, jan_chlorophyll$jan_chlorophyll))

jan_chlorophyll <- jan_chlorophyll[!jan_chlorophyll$jan_chlorophyll == "NA", ]

dec_chlorophyll <- dec_chlorophyll[!dec_chlorophyll$dec_chlorophyll == "NA", ]

jan_dec <- jan_dec[!jan_dec$chlorophyll == "NA", ]
```

\#run through the empirical formulas

``` r
dec99 <- -88.4*dec_chlorophyll+360.45
jan00 <- -101.3*jan_chlorophyll+354.78
dec04jan05 <- -98.8*jan_dec+358.24
upwelling <- -3.36*SST$SST+373.85 #all sst



par(mfrow = c(4, 2), mar = c(4, 4, 1, 1))


plot(dec_chlorophyll, dec99, type = "b", col = "blue", main = "Dec 99", xlim = c(0,1), xlab = "chlorophyll concentration µmol m-2", ylab = "pCO2")

plot(jan_chlorophyll, jan00, type = "b", col = "red", main = "Jan 00", xlim = c(0,1),  xlab = "chlorophyll concentration µmol m-2", ylab = "pCO2")

plot(jan_dec, dec04jan05, type = "b", col = "purple", main = "Dec 04 - Jan 05", xlim = c(0,1),  xlab = "chlorophyll concentration µmol m-2", ylab = "pCO2")

plot(SST$SST, upwelling, type = "b", col = "dark green", main = "Upwelling", xlab = "SST degrees celcius", ylab = "pCO2")
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-12-1.png)<!-- -->

``` r
set.seed(10)

mooring_random <- mooring[sample(nrow(mooring), 163), ]
mooring_random <- as.numeric(mooring_random$xCO2..SW..wet...umol.mol.)

money_frame <- data.frame(mooring_random, upwelling)

moneyshot_lm <- lm(mooring_random ~ upwelling, data = money_frame)

plot(money_frame$upwelling, money_frame$mooring_random, xlab = "upwelling data calculated", ylab = "in situ data mooring", main = "pCO2 calculated vs in situ")
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

``` r
anova <- aov(mooring_random ~ upwelling, data = money_frame)
summary(anova)
```

    ##              Df Sum Sq Mean Sq F value Pr(>F)
    ## upwelling     1    878   877.5   0.938  0.334
    ## Residuals   161 150561   935.2

``` r
summary(moneyshot_lm)
```

    ## 
    ## Call:
    ## lm(formula = mooring_random ~ upwelling, data = money_frame)
    ## 
    ## Residuals:
    ##    Min     1Q Median     3Q    Max 
    ## -62.10 -20.50  -4.88  15.54 152.49 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)   
    ## (Intercept) 306.5675    99.6258   3.077  0.00246 **
    ## upwelling     0.3006     0.3103   0.969  0.33414   
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 30.58 on 161 degrees of freedom
    ## Multiple R-squared:  0.005795,   Adjusted R-squared:  -0.0003804 
    ## F-statistic: 0.9384 on 1 and 161 DF,  p-value: 0.3341

``` r
cor(mooring_random, upwelling, method = "pearson")
```

    ## [1] 0.07612328

``` r
jan <- data.frame(jan00)
```

``` r
jan_dec <- data.frame(jan_dec)
jan_dec <- jan_dec[!is.na(jan_dec$jan_dec), ]
```

\#takes january and december mooring data

``` r
mooring$Date <- as.Date(mooring$Date, format = "%m/%d/%Y")
december_mooring <- subset(mooring, format(Date, "%m") == "12")
january_mooring <- subset(mooring, format(Date, "%m") == "01")

dec_jan_mooring <- rbind(december_mooring, january_mooring)
dec_jan_mooring <- data.frame(dec_jan_mooring)
```

``` r
set.seed(1)

dec_jan_mooring <- dec_jan_mooring[sample(nrow(dec_jan_mooring), 27), ]
dec_jan_mooring_rand <- as.numeric(dec_jan_mooring$xCO2..SW..wet...umol.mol.)

money_frame1 <- data.frame(dec_jan_mooring_rand, jan_dec)

moneyshot_lm1 <- lm(dec_jan_mooring_rand ~ jan_dec, data = money_frame1)

plot(money_frame1$jan_dec, money_frame1$dec_jan_mooring_rand, xlab = "december and january data calculated", ylab = "in situ data mooring jan and dec", main = "pCO2 calculated vs in situ in january and december")
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-17-1.png)<!-- -->

``` r
anova1 <- aov(dec_jan_mooring_rand ~ jan_dec, data = money_frame1)
summary(anova1)
```

    ##             Df Sum Sq Mean Sq F value Pr(>F)
    ## jan_dec      1    165   164.9   1.109  0.302
    ## Residuals   25   3718   148.7

``` r
summary(moneyshot_lm1)
```

    ## 
    ## Call:
    ## lm(formula = dec_jan_mooring_rand ~ jan_dec, data = money_frame1)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -23.735  -6.369  -2.398   3.158  30.547 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  385.505      2.928 131.676   <2e-16 ***
    ## jan_dec       -3.632      3.450  -1.053    0.302    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 12.2 on 25 degrees of freedom
    ## Multiple R-squared:  0.04246,    Adjusted R-squared:  0.004156 
    ## F-statistic: 1.109 on 1 and 25 DF,  p-value: 0.3025

``` r
cor(dec_jan_mooring_rand, jan_dec, method = "pearson")
```

    ## [1] -0.2060524

``` r
hist(upwelling)
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-18-1.png)<!-- -->

``` r
hist(dec04jan05)
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-18-2.png)<!-- -->

``` r
hist(jan00)
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-18-3.png)<!-- -->

``` r
hist(dec99)
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-18-4.png)<!-- -->

``` r
range(upwelling)
```

    ## [1] 305.6065 364.4680

``` r
dec99
```

    ##  [1] 331.53215 343.63632 318.91968 305.02320 345.53717 334.23889 343.85871
    ##  [8] 328.61914  23.28282 307.28247 291.53403 331.77592 344.47638        NA

``` r
dec_chlorophyll
```

    ##  [1] 0.3271250 0.1902000 0.4698000 0.6270000 0.1686972 0.2965058 0.1876843
    ##  [8] 0.3600776 3.8141084 0.6014427 0.7795924 0.3243675 0.1806970        NA

``` r
names(mooring)
```

    ##  [1] "Mooring.Name"               "Latitude"                  
    ##  [3] "Longitude"                  "Date"                      
    ##  [5] "Time"                       "xCO2..SW..wet...umol.mol." 
    ##  [7] "CO2.SW.QF"                  "H2O.SW..mmol.mol."         
    ##  [9] "xCO2..Air..wet...umol.mol." "CO2.Air.QF"                
    ## [11] "H2O.Air..mmol.mol."         "Licor.Atm.Pressure...hPa." 
    ## [13] "Licor.Temp..C."             "MAPCO2..O2"                
    ## [15] "SST..C."                    "Salinity"                  
    ## [17] "xCO2..SW..dry...umol.mol."  "xCO2..Air..dry...umol.mol."
    ## [19] "fCO2..SW..sat..uatm"        "fCO2..Air..sat..uatm"      
    ## [21] "dfCO2"                      "pCO2.SW..sat..uatm"        
    ## [23] "pCO2.Air..sat..uatm"        "dpCO2"                     
    ## [25] "X"                          "X.1"                       
    ## [27] "X.2"                        "X.3"                       
    ## [29] "X.4"                        "X.5"                       
    ## [31] "X.6"                        "X.7"

``` r
x <- subset(mooring, xCO2..SW..wet...umol.mol. > 0)

hist(x$xCO2..SW..wet...umol.mol.)
```

![](mooring-vs-calculated_files/figure-gfm/unnamed-chunk-22-1.png)<!-- -->

``` r
dec99frame <- data.frame(dec99)
```
