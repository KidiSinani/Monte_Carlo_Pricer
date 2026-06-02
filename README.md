# Monte Carlo Option Pricer

A from-scratch implementation of Monte Carlo simulation for pricing European options, built in Python using NumPy and Matplotlib.

## What this project does

- Simulates asset price paths using Geometric Brownian Motion (GBM)
- Prices European call and put options via Monte Carlo simulation
- Validates results against the Black-Scholes closed-form solution
- Demonstrates convergence as the number of simulated paths increases
- Implements antithetic variates for variance reduction
- Computes option Greeks (Delta, Gamma, Vega, Theta) via finite differences

## Results

| Method | Call Price | Put Price |
|---|---|---|
| Monte Carlo (100,000 paths) | €4.5912 | €3.3881 |
| Black-Scholes | €4.6150 | €3.3728 |
| Error | -€0.0238 | +€0.0153 |

Antithetic variates reduced standard error from **0.0649 to 0.0333** using the same number of paths.

## Parameters used

| Parameter | Value |
|---|---|
| Asset price S0 | €100 |
| Strike price K | €100 |
| Time to expiry T | 0.25 years (3 months) |
| Risk-free rate r | 5% |
| Volatility σ | 20% |

## Project structure
monte_carlo_pricer/
│
├── module1_option_payoffs.ipynb   # payoff functions and P&L diagram
├── module2_gbm.ipynb              # GBM simulation and full pricer
└── README.md

## Tech stack

Python 3.11 · NumPy · Matplotlib · SciPy

## Background

Built as part of a summer quantitative finance project alongside a Master in Economic Research at CERGE-EI (Charles University, Prague). The project covers the mathematical foundations of option pricing and Monte Carlo methods from scratch.