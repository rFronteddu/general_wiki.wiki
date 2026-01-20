The following code assumes AP is a an object of type ts (class(AP) == "ts":
```
data(AirPassengers)
AP <- AirPassengers
start(AP); end(AP); frequency(AP)
```

Prints:
```
Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec
1949 112 118 132 129 121 135 148 148 136 119 104 118
1950 115 126 141 135 125 149 170 170 158 133 114 140
1951 145 150 178 163 172 178 199 199 184 162 146 166
...

[1] 1949 1
[1] 1960 12
[1] 12
```

A simple plot of passengers over time can be obtained by:
```
plot(AP, ylab = "Passengers (1000's)")
```


The aggregate function can be used to remove seasonal effects:
```
plot(aggregate(AP))
```

To read a table from the web and convert it to a t.s.:
```
www <- "http://www.massey.ac.nz/~pscowper/ts/Maine.dat"
Maine.month <- read.table(www, header = TRUE)
attach(Maine.month)
Maine.month.ts <- ts(unemploy, start = c(1996, 1), freq = 12)
Maine.annual.ts <- aggregate(Maine.month.ts)/12

layout(1:2)
plot(Maine.month.ts, ylab = "unemployed (%)")
plot(Maine.annual.ts, ylab = "unemployed (%)")
```

We can calculate monthly variations and compare them to the average using the window command:
```
Maine.Feb <- window(Maine.month.ts, start = c(1996,2), freq = TRUE)
Maine.Aug <- window(Maine.month.ts, start = c(1996,8), freq = TRUE)
Feb.ratio <- mean(Maine.Feb) / mean(Maine.month.ts)
Aug.ratio <- mean(Maine.Aug) / mean(Maine.month.ts)

Feb.ratio or Aug.ratio to print the ratio will give 1.223 (22% higher) for example
```

You can create multiple time series from data:
```
www <- "http://www.massey.ac.nz/~pscowper/ts/cbe.dat"
CBE <- read.table(www, header = T)

> CBE[1:4, ]
choc beer elec
1 1451 96.3 1497
2 2037 84.4 1463
3 2477 91.2 1648
4 2785 81.9 1595
...
```
The data above contains three series plotted below:
```
Elec.ts <- ts(CBE[, 3], start = 1958, freq = 12)
Beer.ts <- ts(CBE[, 2], start = 1958, freq = 12)
Choc.ts <- ts(CBE[, 1], start = 1958, freq = 12)
plot(cbind(Elec.ts, Beer.ts, Choc.ts))
```

You can plot two time series (and find their intersection) in the same plot as follows:
```
AP.elec <- ts.intersect(AP, Elec.ts)
start(AP.elec)
[1] 1958 1

end(AP.elec)
[1] 1960 12

AP <- AP.elec[,1]; Elec <- AP.elec[,2]

layout(1:2)
plot(AP, main = "", ylab = "Air passengers / 1000's")
plot(Elec, main = "", ylab = "Electricity production / MkWh")
plot(as.vector(AP), as.vector(Elec),
xlab = "Air passengers / 1000's",
ylab = "Electricity production / MWh")
abline(reg = lm(Elec ~ AP))
```

And find the correlation between two using:
```
cor(AP, Elec) 
// remember correlation does not imply causation,
// remember to remove trends and seasonal effects to avoid thinking that things are correlated when they are not
```

Financial data is often in quarterly periods of three months, with the fiorst quarter being January to March and the last quarter being October to
December. They can be read into R from the book website and converted to
a quarterly time series as follows:

```
www <- "http://www.massey.ac.nz/~pscowper/ts/pounds_nz.dat"
Z <- read.table(www, header = T)
Z[1:4, ]
[1] 2.92 2.94 3.17 3.25

Z.ts <- ts(Z, st = 1991, fr = 4)
plot(Z.ts, xlab = "time / years", ylab = "Quarterly exchange rate in $NZ / pound")
```

The window function can be used to extract subseries:
```
Z.92.96 <- window(Z.ts, start = c(1992, 1), end = c(1996, 1))
Z.96.98 <- window(Z.ts, start = c(1996, 1), end = c(1998, 1))

layout (1:2)
plot(Z.92.96, ylab = "Exchange rate in $NZ/pound", xlab = "Time (years)" )
plot(Z.96.98, ylab = "Exchange rate in $NZ/pound", xlab = "Time (years)" )
```

Another good data is the global temperature series: 
```
www <- "http://www.massey.ac.nz/~pscowper/ts/global.dat"
Global <- scan(www)
Global.ts <- ts(Global, st = c(1856, 1), end = c(2005, 12), fr = 12)
Global.annual <- aggregate(Global.ts, FUN = mean) // It is the trend that is of most concern, so the aggregate function is used to remove any seasonal effects within each year and produce an annual series of mean temperatures for the period 1856 to 2005. We can avoid explicitly dividing by 12 if we specify FUN=mean in the aggregate function.
plot(Global.ts)
plot(Global.annual)

New.series <- window(Global.ts, start=c(1970, 1), end=c(2005, 12))
New.time <- time(New.series)
plot(New.series); abline(reg=lm(New.series ~ New.time))

// We cannot simply attribute correlations because two unrelated time series will be correlated if they both contain a trend. 
```

We can estimate trends and seasonal effects using a moving average method with decompose.

```
plot(decompose(Elec.ts))
Elec.decom <- decompose(Elec.ts, type = "mult")
plot(Elec.decom)
Trend <- Elec.decom$trend
Seasonal <- Elec.decom$seasonal
ts.plot(cbind(Trend, Trend * Seasonal), lty = 1:2)
```

If a original series shows increasing variance a multiplicative model is adequate. If it also shows increasing random component a log model may be better.

The cycle function can be used to extract the seasons for each item of data. The plots can be put in a single graphics window using the layout function, which takes as input a vector (or matrix) for the location of each plot in the display window. The resulting boxplot and annual series are shown in
```
layout(1:2)
plot(aggregate(AP))
boxplot(AP ~ cycle(AP))
```

The autocorrelations of x are stored in the vector acf(x)$acf, with the lag k autocorrelation located in acf(x)$acf[k+1]. For example, the lag 1 autocorrelation for waveht is
```
> acf(waveht)$acf[2]
```

The first entry, acf(waveht)$acf[1], is r0 and equals 1.

Although we want to know about trends and seasonal patterns in a time series, we do not necessarily rely on the correlogram to identify them. The main use of the correlogram is to detect autocorrelations in the time series after we have removed an estimate of the trend and seasonal variation. In the code below, the air passenger series is seasonally adjusted and the trend removed using decompose. To plot the random component and draw the correlogram, we need to remember that a consequence of using a centred moving average of 12 months to smooth the time series, and thereby estimate the trend, is that the first six and last six terms in the random component cannot be calculated and are thus stored in R as NA.

```
> data(AirPassengers)
> AP <- AirPassengers
> AP.decom <- decompose(AP, "multiplicative")
> plot(ts(AP.decom$random[7:138]))
> acf(AP.decom$random[7:138])
```

The correlogram suggests either a damped cosine shape that is characteristic of an autoregressive model of order 2 or that the seasonal adjustment has not been entirely effective.

The latter explanation is unlikely because the decomposition does estimate twelve independent monthly indices. If we investigate further, we see that the standard deviation of the original series from July until June is 109, the standard  deviation of the series after subtracting the trend estimate is 41, and the standard deviation after seasonal adjustment is just 0.03. The reduction in the standard deviation shows that the seasonal adjustment has been very effective.

```
sd(AP[7:138])
[1] 109
> sd(AP[7:138] - AP.decom$trend[7:138])
[1] 41.1
> sd(AP.decom$random[7:138])
[1] 0.0335
```

Monthly effective inflows (m3s−1) to the Font Reservoir in Northumberland for the period from January 1909 until December 1980 have been provided by Northumbrian Water PLC.

There is a statistically significant correlation at lag 1. The physical interpretation is that the inflow next month is more likely than not to be above average if the inflow this month is above average. Similarly, if the inflow this month is below average it is more likely than not that next month’s inflow will be below average. The explanation is that the groundwater supply can be thought of as a slowly discharging reservoir. If groundwater is high one month it will augment inflows, and is likely to do so next month as well. Given this explanation, you may be surprised that the lag 1 correlation is not higher.
The explanation for this is that most of the inflow is runoff following rainfall, and in Northumberland there is little correlation between seasonally adjusted rainfall in consecutive months. An exponential decay in the correlogram is typical of a first-order autoregressive model (Chapter 4). The correlogram of the adjusted inflows is consistent with an exponential decay. However, given the sampling errors for a time series of this length, estimates of autocorrelation at higher lags are unlikely to be statistically significant. This is not a practical limitation because such low correlations are inconsequential. When
we come to identify suitable models, we should remember that there is no one correct model and that there will often be a choice of suitable models. We may make use of a specific statistical criterion such as Akaike’s information criterion

```
www <- "http://www.massey.ac.nz/~pscowper/ts/Fontdsdt.dat"
> Fontdsdt.dat <- read.table(www, header=T)
> attach(Fontdsdt.dat)
> plot(ts(adflow), ylab = 'adflow')
> acf(adflow, xlab = 'lag (months)', main="")
```

When R complains about NA (caused for example by moving average) you can omit them from the calculation:

```
cf(na.omit(Font.deco$random))
```

The ts.union function binds time series with a common frequency, padding
with ‘NA’s to the union of their time coverages. If ts.union is used within
the acf command, R returns the correlograms for the two variables and the
cross-correlograms in a single figure.

```
acf(ts.union(App.ts, Act.ts))
```

The ccf can be calculated for any two time series that overlap, but if they both have trends or similar seasonal effects, these will dominate Here we remove the trend using decompose, which uses a centred moving average of the four quarters

```
app.ran <- decompose(App.ts)$random
> app.ran.ts <- window (app.ran, start = c(1996, 3) )
> act.ran <- decompose (Act.ts)$random
> act.ran.ts <- window (act.ran, start = c(1996, 3) )
> acf (ts.union(app.ran.ts, act.ran.ts))
> ccf (app.ran.ts, act.ran.ts)
print(acf(ts.union(app.ran.ts, act.ran.ts)))
```

Fitting a BASS model to yearly sales of VCRs in the US home market between 1980 and 1989 (Bass website) using the R non-linear least squares function nls. The variable T79 is the year from 1979, and the variable Tdelt is the time from 1979 at a finer resolution of 0.1 year for plotting the Bass curves. The cumulative sum function cumsum is useful for monitoring changes in the mean level of the process.

```
T79 <- 1:10
> Tdelt <- (1:100) / 10
> Sales <- c(840,1470,2110,4000, 7590, 10950, 10530, 9470, 7790, 5890)
> Cusales <- cumsum(Sales)
> Bass.nls <- nls(Sales ~ M * ( ((P+Q)^2 / P) * exp(-(P+Q) * T79) ) /
(1+(Q/P)*exp(-(P+Q)*T79))^2, start = list(M=60630, P=0.03, Q=0.38))
> summary(Bass.nls)

Bcoef <- coef(Bass.nls)
m <- Bcoef[1]
p <- Bcoef[2]
q <- Bcoef[3]
ngete <- exp(-(p+q) * Tdelt)
Bpdf <- m * ( (p+q)^2 / p ) * ngete / (1 + (q/p) * ngete)^2
plot(Tdelt, Bpdf, xlab = "Year from 1979",
ylab = "Sales per year", type='l')
points(T79, Sales)
Bcdf <- m * (1 - ngete)/(1 + (q/p)*ngete)
plot(Tdelt, Bcdf, xlab = "Year from 1979",
ylab = "Cumulative sales", type='l')
points(T79, Cusales)
```

In R, simulation is usu-
ally straightforward, and most standard statistical distributions are simulated
using a function that has an abbreviated name for the distribution prefixed
with an ‘r’ (for ‘random’).1 For example, rnorm(100) is used to simulate 100
independent standard normal variables, which is equivalent to simulating a
Gaussian white noise series of length 100.

Other prefixes are also available to calculate properties for standard distributions;
e.g., the prefix ‘d’ is used to calculate the probability (density) function.

The function set.seed is used to provide a starting point (or seed) in
the simulations, thus ensuring that the simulations can be reproduced.

```
set.seed(1)
w <- rnorm(100)
plot(w, type = "l")
```

histogram of a Gaussian white noise series
```
x <- seq(-3,3, length = 1000)
> hist(rnorm(100), prob = T); points(x, dnorm(x), type = "l")
```

The following commands can be used to simulate random walk data for x:

The first command above places a white noise series into w and uses this
series to initialise x. The ‘for’ loop then generates the random walk

```
> x <- w <- rnorm(1000)
> for (t in 2:1000) x[t] <- x[t - 1] + w[t]
> plot(x, type = "l"
```

The first-order differences of a random walk are a white noise series, so the
correlogram of the series of differences can be used to assess whether a given
series is reasonably modelled as a random walk.

acf(diff(x))

Pacf can be used to print partial autocorr to find the order of an AR process (AR(p) will have no significant partial correlation after lag p):
```
> set.seed(1)
> x <- w <- rnorm(100)
> for (t in 2:100) x[t] <- 0.7 * x[t - 1] + w[t]
> plot(x, type = "l")
> acf(x)
> pacf(x)
```