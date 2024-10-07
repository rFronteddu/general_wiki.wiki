![binomiali](https://github.com/user-attachments/assets/5b74246d-333b-47c0-9570-397683fd4843)

The formula uses combinatorics to express the probability of getting x (first term) and the probability that the rest is not x (second term). We also define p(x) as the favored outcomes over the sample space.
* Binomial events are a sequence of identical Bernoulli events.
* X ~ B(n, p): "Variable X follows a Binomial distribution with n trials and a likelihood of p to succeed in each individual trial."
* Bern(p) = B(1, p)
* E(Bern) indicates which outcome we expect for a single trial
* E(B) indicates the number of times we expect to get a specific outcome.

The likelihood of getting an outcome a specific number of times where each trial is a Bern event. To get the desired outcome y times, we also need to get the alternative outcome n- y times. There is also more than one way to reach the same outcome but since the order doesn't matter, we use the formula for combination.

Example: Combination in which 4 out of 6 can be successful == pick 4 elements out of a sample space of 6.

$\[
\binom{6}{4} = \frac{6!}{4!(6-4)!} = \frac{6!}{4!2!}
\] $