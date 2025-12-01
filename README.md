# options-pricing-library

inital upload: 11/30/25

For this semester’s project, I chose option pricing due to my interest in quantitative finance.

Part 1.1: European Option Pricing
I began by pricing European options using the standard Black-Scholes model as a baseline. I simulated price paths for vanilla European puts and calls using a Monte Carlo method. Specifically, I modeled the underlying asset using geometric Brownian motion:
St+Δt = St × exp((r - 0.5 × sigma²) × Δt + sigma × √Δt × Z), where Z is a standard normal random variable.
For each path, payoffs were discounted back to present value using exp(-r × T). To improve estimation accuracy and reduce variance, I employed antithetic variates, simulating each path using both Z and -Z.

Part 1.2: Greeks Estimation
Delta, gamma, vega, and rho were estimated using central finite differences, while theta was approximated using a forward difference in time to avoid negative time values. Monte Carlo simulation with antithetic variates was employed to estimate these sensitivities. I developed a library of reusable functions for finite differences and Monte Carlo simulation, which streamlined the estimation process and allowed for consistent, modular calculation of option prices and Greeks.

Part 2.1: American Option Pricing
With the remaining time, I attempted to price standard American puts and calls using the Longstaff-Schwarz least-squares Monte Carlo algorithm. In this approach, simulated paths of the underlying were generated similarly to the European case. At each time step, starting from maturity and moving backward, the continuation value was estimated by regressing discounted future payoffs onto a polynomial of the current asset price (typically including 1, S, S²). The immediate exercise payoff was then compared with this continuation value to determine the optimal exercise decision.
I initially assumed Longstaff-Schwarz would provide a complete solution for American options; however, I learned it only yields a lower bound. For upper bound estimates, the Andersen-Broadie method is typically used, which involves duality-based techniques to bound the true option value. Future work would include implementing Andersen-Broadie to estimate both lower and upper bounds, as well as calculating Greeks for American options.

