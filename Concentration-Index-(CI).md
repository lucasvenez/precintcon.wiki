The Concentration Index (CI) [\[1\]](http://www.google.com) is calculated as:

```
library(precintcon)

precipt <- read.data("C:/R/precintcon/data.csv", sep = ";", dec = ".", header = T)

ci(precipt)
```