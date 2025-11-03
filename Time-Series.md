The obvious correlation introduced by the sampling of adjacent points in time can severely restrict the applicability of the many conventional statistical methods traditionally dependent on the assumption that these adjacent observations are independent and identically distributed. The systematic approach by which one goes about answering the mathematical and statistical questions posed by these time correlations is commonly referred to as time series analysis.

In our view, the first step in any time series investigation always involves careful examination of the recorded data plotted over time. This scrutiny often suggests the method of analysis as well as statistics that will be of use in summarizing the information in the data. Before looking more closely  at the particular statistical methods, it is appropriate to mention that two separate, but not necessarily mutually exclusive, approaches to time series analysis exist, commonly identified as the time domain approach and the frequency domain approach.

**The time domain approach** views the investigation of lagged relationships as most important (e.g., how does what happened today affect what will happen tomorrow), whereas **the frequency domain approach** views the investigation of cycles as most important (e.g., what is the economic cycle through periods of expansion and recession).

The primary objective of time series analysis is to develop mathematical models that provide plausible descriptions for sample data to provide a statistical setting for describing the character of data that seemingly fluctuate in a random fashion over time, we assume a time series can be defined as a collection of random variables indexed according to the order they are obtained in time. The observed values of a stochastic process are referred
to as a realization of the stochastic process.

In general, a collection of random variables, $${x_t}$$, indexed by t is referred to as a **stochastic process**. Theoretical developments also rest on the idea that a continuous parameter time series should be specified in terms of finite-dimensional distribution functions defined over a finite number of points in time. The appearance of data can be changed completely by adopting an insufficient sampling rate.

A simple kind of generated series might be a collection of uncorrelated random variables, $$w_t$$, with mean 0 and finite variance $$\sigma_w^2$$. The time series generated from uncorrelated variables is used as a model for noise in engineering applications, where it is called **white noise**; we shall denote this process as $$w_t \sim wn(0, \sigma_W^2$$). The designation white originates from the analogy with white light and indicates that
all possible periodic oscillations are present with equal strength. 

We will sometimes require the noise to be independent and identically distributed (iid) random variables with mean 0 and variance $$\sigma_w^2$$. We distinguish this by writing $$w_t \sim iid(0, \sigma_w^2)$$ or by saying **white independent** noise or iid noise.

A particularly useful white noise series is **Gaussian white noise**, wherein the $$w_t$$ are independent normal random variables, with mean 0 and variance $\sigma_w^2$; or more succinctly, $$w_t \sim iid N(0, \sigma_w^2)$$.

If the stochastic behavior of all time series could be explained in terms of the white noise model, classical statistical methods would suffice.

A linear combination of values in a time series is referred to, generically, as a filtered series.

## Measures of Dependence
A complete description of a time series, observed as a collection of n random variables at arbitrary time points $$t_1, t_2, ..., t_n$$, for any positive integer n, is provided by the **joint distribution function**, evaluated as the probability that the values of the series are jointly less than the n constants, $$c_1, c_2, ..., c_n$$; i.e.,

$$F_{t_1,t_2,...,t_n} (c_1, c_2, ..., c_n) = Pr(x_{t_1} \leq c_1, x_{t_2} \leq c_2, ..., x_{t_n} \leq c_n)$$

Unfortunately, these multidimensional distribution functions cannot usually be written easily unless the random variables are jointly normal, in which case the joint density has the well-known form. Although the joint distribution function describes the data completely, it is an unwieldy tool for displaying and analyzing time series data. The distribution function above must be evaluated as a function of n arguments, so any plotting of the
corresponding multivariate density functions is virtually impossible. The marginal distribution functions

$$F_t(x) = P{x_t \leq x}$$

or the corresponding marginal density functions

$$f_t(x)=\frac{\partial F_t(x)}{\partial x}$$

when they exist, are often informative for examining the marginal behavior of a series.

Another informative marginal descriptive measure is the **mean function** defined as

$$mu_x(t) = E[x_t] = \int_{-\infty}^{\infty} x \, f_t(x) \,dx$$

provided it exists, where E denotes the usual expected value operator. When no confusion exists about which time series we are referring to, we will drop a subscript and write $$\mu_{xt}$$ as $$\mu_t$$.

The lack of independence between two adjacent values $$x_s$$ and $$x_t$$ can be assessed numerically, as in classical statistics, using the notions of **covariance and correlation**. Assuming the variance of $$x_t$$ is finite, we have the following definition:

**The autocovariance** function is defined as the second moment product:

$$\gamma_x(s, t) = cov(x_s, x_t) = E\left[(x_s - \mu_s)(x_t - \mu_t)\right]$$

for all s and t. When no possible confusion exists about which time series we are referring to, we will drop the subscript here too.

The **autocovariance** measures the linear dependence between two points on the same series observed at different times.

Very smooth series exhibit autocovariance functions that stay large even when the t and s are far apart, whereas choppy series tend to have autocovariance functions that are nearly zero for large separations.

Recall from classical statistics that if the autocovariance of $x_s$$ and $x_t$ is 0 $x_s$$ and $x_t$ are not linearly related, but there
still may be some dependence structure between them. If $x_s$$ and $x_t$ are bivariate normal then a 0 autocovariance ensures independence. For s=t the autocovariance reduces to the variance.

### Autocovariance of white noise:
The white noise series $w_t$ has $E(w_t)$ = 0 and

$$\gamma_w(s, t) = cov(w_s, w_t) = \sigma^2_t \text{if s = t and 0 otherwise}$$



