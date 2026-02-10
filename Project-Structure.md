# Project Structure

The simulator follows a clean, modular architecture inspired by real quant research libraries.

```
stochastic-price-simulator/
│
├── src/
│   ├── processes/
│   │   ├── gbm.py
│   │   ├── ornstein_uhlenbeck.py
│   │   ├── jump_diffusion.py
│   │   ├── student_t_noise.py
│   │   └── __init__.py
│   │
│   ├── utils/
│   │   ├── plot.py
│   │   └── stats.py
│   │
│   └── main.py
│
├── notebooks/
│   └── demo.ipynb
│
├── tests/
│
├── requirements.txt
└── README.md
```

---

## 📂 Folder Breakdown

### **src/processes/**
Contains all stochastic models.  
Each model is a standalone class with a `simulate_path()` method.

### **src/utils/**
Utility functions for plotting and statistics.

### **src/main.py**
Entry point for running simulations.

### **notebooks/**
Interactive demos and visualizations.

### **tests/**
Unit tests (optional but recommended).

---

## 🧱 Design Principles

- Each model is isolated and testable  
- No circular imports  
- Absolute imports for clarity  
- Expandable architecture  
- Easy to integrate new models  

---

This structure mirrors real quant research codebases.
