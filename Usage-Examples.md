# Usage Examples

Here are practical examples of how to run each model.

---

## ▶️ GBM Example

```python
from src.processes.gbm import GeometricBrownianMotion
from src.utils.plot import plot_price_path

gbm = GeometricBrownianMotion(mu=0.05, sigma=0.2)
prices = gbm.simulate_path(1000, S0=100)
plot_price_path(prices)
```

---

## ▶️ OU Example

```python
from src.processes.ornstein_uhlenbeck import OrnsteinUhlenbeck

ou = OrnsteinUhlenbeck(mu=0.0, theta=1.0, sigma=0.2)
path = ou.simulate_path(1000, X0=0.5)
plot_price_path(path)
```

---

## ▶️ Jump Diffusion Example

```python
from src.processes.jump_diffusion import JumpDiffusion

jd = JumpDiffusion(lambda_=0.4)
prices = jd.simulate_path(1000)
plot_price_path(prices)
```

---

## ▶️ Student‑t Noise Example

```python
from src.processes.student_t_noise import StudentTNoiseModel

model = StudentTNoiseModel(df=4, scale=0.03)
prices, returns = model.simulate_path(1000)
plot_price_path(prices)
plot_return_distribution(returns)
```

---

These examples are also available in `notebooks/demo.ipynb`.
