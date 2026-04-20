# AZ Diamondbacks Batting Order Optimization

A Monte Carlo simulation in R that finds the optimal batting lineup for the Arizona Diamondbacks using real 2024 player statistics. Built as a course project for a Simulation & Modeling class.

## Approach

Each simulation runs 100 games per lineup configuration, modeling at-bats probabilistically from per-player rates:
- On-base percentage (OBP)
- Walk rate
- Single, double, triple, and home run rates

After testing 1,000 randomly sampled lineups, the top three are compared against the team's typical batting order using boxplot distributions of runs scored.

## Data

`az_dbacks_stats 1.csv` — 2024 Arizona Diamondbacks player statistics

## Tech Stack

R, tidyverse, GA (genetic algorithm), ggplot2
