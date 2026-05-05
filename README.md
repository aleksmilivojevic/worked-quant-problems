# Worked Quant Problems

This repo contains short writeups for several probability/statistics problems:

- `expected number of longest runs.pdf`: Studies a sequence of $n$ fair coin tosses, defines the longest run of heads and how many times that longest run appears, and argues that the expected number of longest runs converges to $\frac{1}{\ln(2)}$ as $n$ grows.

- `three numbers game.pdf`: Solves the optimal stopping version of the "three numbers" game, where three i.i.d. uniform `[0,1]` draws arrive one at a time and you want to maximize the chance of stopping on the largest. The writeup derives the optimal double-threshold strategy.

- `ccb via linreg.pdf` (common correlation bounds via linear regression): Uses an ordinary least squares regression setup to derive the standard bounds for a common pairwise correlation $\rho$ among $n+1$ random variables, recovering the feasible range $-\frac{1}{n} \leq \rho \leq 1$.

- `expected max of four iid standard gaussians.pdf`: Calculates the expected maximum of four iid $N(0,1)$ random variables. There is a nice closed form solution. The technique applies to $n = 1,2,3,4,5$, but beyond $n \geq 6$ becomes infeasible.
