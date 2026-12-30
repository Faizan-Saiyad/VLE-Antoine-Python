# VLE-Antoine-Python
# Antoine Equation and Benzene-Toluene VLE in Python

Python models for vapor pressure and vapor-liquid equilibrium (VLE).

## What it does
- Plots vapor pressure vs temperature for water, ethanol, benzene and toluene using the Antoine equation
- Calculates normal boiling points at 1 atm (760 mmHg)
- Solves bubble and dew point temperatures for benzene-toluene using Raoult's law
- Generates T-x-y and x-y diagrams

## Results
- Normal boiling points: water 100.0 °C, ethanol 78.3 °C, benzene 80.1 °C, toluene 110.6 °C
- Benzene-toluene at x = 0.5: bubble point 92.1 °C, dew point (y = 0.5) 98.8 °C

## Assumptions
- Ideal solution (Raoult's law), suitable for benzene-toluene
- Antoine constants (mmHg, °C, log10) are valid only within their stated temperature ranges

## Tools
Python, NumPy, SciPy, Matplotlib

## Plots
![Vapor pressure](antoine_plot.png)
![T-x-y diagram](benzene_toluene_txy.png)
