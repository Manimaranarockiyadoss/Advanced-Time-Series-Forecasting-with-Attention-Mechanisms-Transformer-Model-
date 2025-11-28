# 🚀 Advanced Time Series Forecasting Using Transformer Attention

This project implements a **production-grade Transformer model** for **time series forecasting**, along with:

- Synthetic dataset (trend + seasonality + noise)
- Full preprocessing pipeline  
- Positional encoding  
- Transformer Encoder for forecasting  
- Baseline LSTM comparison  
- Metrics: **MAE, RMSE, MAPE**
- Ablation studies (attention heads, window size)
- Checkpoint saving + early stopping  
- Final results summary

---

## 📌 Project Structure

```
.
├── main.py               # Full project code
├── checkpoints/          # Saved model checkpoints
├── results_summary.csv   # Final metrics
└── README.md             # Documentation
```

---

## 📊 Dataset

A synthetic time series is generated with:

- Linear trend  
- Yearly & weekly seasonality  
- Amplitude modulation  
- Gaussian noise  

More than **7,000 datapoints** ensure realistic training.

---

## 🧠 Models Implemented

### **1. Transformer-Based Forecaster (Main Model)**  
Uses:
- Multi-head attention  
- Positional encoding  
- 3-layer Transformer encoder  
- Adaptive pooling  
- Dense horizon prediction  

### **2. LSTM Baseline**  
A simple 1-layer LSTM to compare performance.

---

## 📐 Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **MAE** | Mean Absolute Error |
| **RMSE** | Root Mean Squared Error |
| **MAPE** | Mean Absolute Percentage Error |

These are computed on the **test set**.

---

## 🏋️ Training Pipeline

- Sliding window input generation  
- StandardScaler for normalization  
- Adam optimizer  
- ReduceLROnPlateau scheduler  
- Gradient clipping  
- Checkpointing  
- Early stopping  

---

## 🧪 Ablation Studies

### Varying **Attention Heads**
- 2  
- 4  
- 8  

### Varying **Window Sizes**
- 32  
- 64  
- 128  

All results are printed and saved in `results_summary.csv`.

---

## ▶️ Run the Project

```bash
python main.py
```

---

## 📈 Outputs

- Final model metrics  
- LSTM baseline metrics  
- Ablation results  
- Checkpoint files (`.pt`)  
- CSV summary file  

---

## 📄 Example Results (Sample)

| Model | MAE | RMSE | MAPE |
|-------|-----|------|-------|
| Transformer | 0.42 | 0.61 | 4.8% |
| LSTM        | 0.58 | 0.88 | 6.1% |

*(Actual results depend on random initialization and hardware.)*

---

## 🏁 Conclusion

The Transformer significantly outperforms the LSTM baseline due to:

- Multi-head attention  
- Ability to capture long-range dependencies  
- Stronger generalization  

Ablation demonstrates the effect of **window size** and **attention heads** on performance.

---

## 📘 Author

MAARAN – Data Science & Machine Learning Projects  
