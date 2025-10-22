# Barrier Option Pricer — Monte Carlo Simulation

**Notebook:** `Pricer of Barrier Options with Monte-Carlo Simulations.ipynb`

## 🎯 Goal

A concise Jupyter Notebook to:

* Download market data (Yahoo Finance)
* Estimate historical volatility
* Price **vanilla options** via Monte Carlo and compare with **Black–Scholes–Merton**
* Price **barrier options (IN/OUT)** via path simulations

---

## ⚙️ Requirements

```bash
pip install numpy pandas yfinance scipy matplotlib jupyter
```

---

## 🚀 Quick Start

1. Clone this repo
2. Launch Jupyter:

   ```bash
   jupyter lab
   ```
3. Open and run the notebook step-by-step

Inputs requested:

* Ticker (e.g. `AAPL`, `^FCHI`)
* Option type (`call` / `put`)
* Strike `K`, maturity `T`, rate `r`, dividend `q`
* Number of simulations `nSim`
* Barrier type (`IN` / `OUT`) and level `L`

---

## 📊 Methods

* Historical volatility from log returns
* Monte Carlo: simulate ( S_T = S_0 e^{(r - 0.5σ^2)T + σ√T Z} )
* Vanilla payoff vs BSM formula
* Barrier payoff depending on path crossing `L`

---

## 🔍 Outputs

* Monte Carlo price (vanilla & barrier)
* Comparison with analytical BSM price

---

## ⚠️ Notes

* Discrete barrier detection → may under/overestimate crossings
* Analytical barrier formulas (16 cases) partially implemented
* Improve precision by increasing `nSim`

---

## 🧑‍💻 Author & License

Author: **Bensaifi Fares**
License: **MIT (2025)**
