
# Volatility Shockwave Simulator

## Creator/Developer
### tubakhxn

## What is this project about?
This project simulates a financial market with sudden volatility spikes and visualizes how options pricing reacts in real-time. It demonstrates volatility clustering, regime switches, and shockwave events, recalculating option prices and Greeks dynamically. The visualization is cinematic and dark-themed.

## Features
- Geometric Brownian Motion for stock price simulation
- Random volatility regime switches
- Sudden crash events (volatility shockwaves)
- Black-Scholes option pricing
- Dynamic calculation of Greeks (Delta, Vega)
- Cinematic, animated visualization with dark theme

## Visualization
- **Top plot:** Animated stock price, volatility spikes highlighted in red
- **Bottom plot:** Live option price updates
- **Side panel:** Vega meter, volatility value, shockwave indicator

## Volatility Clustering
Volatility clustering refers to the phenomenon where periods of high volatility are followed by more high volatility, and low volatility by more low volatility. This simulator demonstrates clustering by switching between volatility regimes and injecting shockwaves.

## Structure
- `main.py`: Entry point, visualization
- `simulator.py`: Market simulation logic
- `pricing.py`: Option pricing and Greeks

## Requirements
See `requirements.txt` for dependencies.

## How to Fork
1. Click the "Fork" button at the top right of the GitHub repository page.
2. Clone your forked repository:
	```bash
	git clone https://github.com/your-username/volatility-shockwave-simulator.git
	```
3. Navigate to the project directory and install dependencies:
	```bash
	cd volatility-shockwave-simulator
	pip install -r requirements.txt
	```
4. Run the simulator:
	```bash
	python main.py
	```
