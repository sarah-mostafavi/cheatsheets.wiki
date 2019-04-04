R


sn <- read.csv("social_networks.csv", header=T) #loading the data into data frame


summary(sn) #summary of the table  
summary(sn$Age) #summary for one variable, min, median, mean,max,quartiles  

# alternative for descriptive statistics:
install.package(psych)
library("psych")
describe(sn)
### Frequencies  

```
site.freq <- table(sn$site)    #creates frequency table 

site.freq <- site.freq[order(site.freq, decreasing =T) #sorting    

prop.table(site.freq)   #give proportion of the total   

round(prop.table(site.freq),2)    #give proportions with 2 decimals
```



###...

```
#what if there are some large outliers that doesn't let you see the rest of the distribution because of their magnitude? one way is to drop them. or modify how you look at the data:

# z-scores to scale the data (fractional number of standard deviations by which the value of an observation or data point is above or below the mean value of what is being observed or measured.)  
times.z <- (scale(sn$Times)  
hist(times.z)  
# log

times.ln0 <- log(sn$Times)  
hist(times.ln0)  
#you'll get undefined value if you loom at describe. then add one to avoid the undefined logs for 0 times

times.ln1 <- log(sn$times+1)  
hist(times.ln1)  
describe(times.ln1)  
