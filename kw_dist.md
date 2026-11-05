# Keywords distribution 
Partition - Indegree    
WK - Partition into 2 modes       
Extract SubPartition (keywords mode)       
Save 3 partitoons in csv file       

Plot: 
```
dat <- read.csv("./Keywords_Indegree.csv", header = TRUE)
names(dat)

plot(dat$Cluster, dat$NG.Freq,
     log = "xy", pch = 16, cex = 0.75,
     xlab = "Frequency", ylab = "# of keywords")

# нули на лог-шкале не отобразятся — уберём их для каждой серии
ng <- subset(dat, NG.Freq > 0)
pg <- subset(dat, PG.Freq > 0)
rg <- subset(dat, RG.Freq > 0)

plot(ng$Cluster, ng$NG.Freq,
     log = "xy", pch = 16, cex = 1, col = "black",
     xlim = range(c(ng$Cluster, pg$Cluster, rg$Cluster)),
     ylim = range(c(ng$NG.Freq, pg$PG.Freq, rg$RG.Freq)),
     xlab = "Frequency of keyword", ylab = "# of keywords with this frequency")

points(pg$Cluster, pg$PG.Freq, pch = 17, cex = 1, col = "red")
points(rg$Cluster, rg$RG.Freq, pch = 18, cex = 1, col = "blue")

legend("topright", legend = c("NG","PG","RG"),
       col = c("black","red","blue"), pch = c(16,17,18))
```
<img width="849" height="809" alt="Rplot_kw_all_upd" src="https://github.com/user-attachments/assets/17ac831f-6896-48a4-b2ed-80ea4bf28f74" />
