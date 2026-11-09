# Citation distribution 
Indegree vectors `(_UPD)`. 
```
setwd("C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/Гранты РНФ/2025 Грант 118/PROCESSING/ANALYSIS/Citations all")
getwd()

d <- read.csv("./NG_Cite_Indeg.vec",header=FALSE,skip=1)$V1
t <- table(d)
t
x <- as.numeric(names(t))
plot(x,t,log="xy",pch=16,cex=0.75,main="Cite input degrees / logs")

len <- length(t)
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='deg',ylab='num', 
       +  main="Citation indegrees cumulative / logs")

# Новый код 
read_indeg <- function(path) {
  d <- read.csv(path, header = FALSE, skip = 1)$V1
  t <- table(d)
  data.frame(x = as.numeric(names(t)),
             y = as.integer(t))
}

f_ng <- read_indeg("./NG_Cite_Indeg_UPD.vec")
f_pg <- read_indeg("./PG_Cite_Indeg_UPD.vec")
f_rg <- read_indeg("./RG_Cite_Indeg_UPD.vec")

# нули на лог-оси не отобразятся — уберём их на всякий случай
f_ng <- subset(f_ng, x > 0 & y > 0)
f_pg <- subset(f_pg, x > 0 & y > 0)
f_rg <- subset(f_rg, x > 0 & y > 0)


plot(f_ng$x, f_ng$y,
     log = "xy", pch = 16, cex = 0.75, col = "black",
     xlim = range(c(f_ng$x, f_pg$x, f_rg$x)),
     ylim = range(c(f_ng$y, f_pg$y, f_rg$y)),
     xlab = "Indegree (citations)",
     ylab = "# of papers",
     main = "Cite input degrees / logs")

points(f_pg$x, f_pg$y, pch = 17, cex = 0.75, col = "red")
points(f_rg$x, f_rg$y, pch = 18, cex = 0.75, col = "blue")

legend("topright",
       legend = c("NG", "PG", "RG"),
       col = c("black", "red", "blue"),
       pch = c(16, 17, 18))

# Проверка (по начальным файлам) 
sum(f_ng$y)              # сколько работ в NG
sum(f_ng$x * f_ng$y)     # суммарное число цитирований в NG

# Нулевые значения 
d3 <- read.csv("./RG_Cite_Indeg_UPD.vec",header=FALSE,skip=1)$V1
t3 <- table(d3)
t3
```
<img width="437" height="440" alt="Cite_Indegree_UPD2" src="https://github.com/user-attachments/assets/cdddc224-2787-4f66-a98a-cef58409181e" />


Zero values for hits: 
NG = 115 works 
PG = 42 works 
RG = 32 works 
