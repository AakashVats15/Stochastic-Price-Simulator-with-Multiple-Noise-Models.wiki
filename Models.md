# Models

This project implements four core stochastic processes used in quantitative finance.

---

## 1. Geometric Brownian Motion (GBM)

**Equation:**

```
dS = μS dt + σS dW
```

**Used for:**

- Black‑Scholes  
- Equity price modeling  
- Basic Monte Carlo simulations  

---

## 2. Ornstein–Uhlenbeck (OU)

**Equation:**

```
dX = θ(μ − X) dt + σ dW
```

**Used for:**

- Mean‑reverting spreads  
- Pairs trading  
- Interest rate models (Vasicek)  

---

## 3. Merton Jump Diffusion

**Equation:**

```
dS/S = (μ − 0.5σ² − λκ) dt + σ dW + J dN
```

**Used for:**

- Modeling sudden price shocks  
- Earnings jumps  
- Crash risk  

---

## 4. Student‑t Noise Model

**Properties:**

- Heavy tails  
- Occasional extreme returns  
- More realistic than Gaussian noise  

**Used for:**

- Stress testing  
- Fat‑tail analysis  
- Risk modeling  

---

Each model is implemented as a clean, modular Python class.
