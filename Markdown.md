# Getting Started

This guide walks you through installation, setup, and running your first simulation.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/stochastic-price-simulator.git
cd stochastic-price-simulator
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Simulator

Always run from the **project root**:

```bash
python src/main.py
```

Switch models by editing:

```python
run_model(model_name="gbm")
```

Available options:

- `"gbm"`
- `"ou"`
- `"jump"`
- `"student_t"`

---

## 🧪 Testing Your Setup

Try running the Student‑t model:

```python
run_model(model_name="student_t")
```

You should see:

- A price path with occasional sharp moves  
- A fat‑tailed return distribution  

---

## 🛠 Requirements

- Python 3.9+
- NumPy
- SciPy
- Matplotlib
- Seaborn

All included in `requirements.txt`.

---

## 📁 Recommended Tools

- VS Code  
- GitHub Desktop  
- Git Bash  
- Jupyter Notebook  

---

You're now ready to explore the models.
