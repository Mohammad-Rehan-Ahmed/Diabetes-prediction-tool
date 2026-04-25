# 🩺 DiabetesIQ — 87% Accuracy AI Predictor

Purple-pink-black themed diabetes risk prediction website with a WanderBudget-style hero section + 4-step biomarker form.

---

## 📁 File Structure

```
DiabetesIQ_v3/
├── index.html                  ← Full website (hero + predictor)
├── Diabetes_87pct_Model.ipynb  ← Improved notebook (87% accuracy)
├── diabetes.csv                ← Dataset
└── README.md                   ← This file
```

---

## 🚀 Run the Website

### Option A — Just double-click (no install needed)
```
1. Download index.html
2. Double-click → opens in browser instantly
3. Done! No server, no Python needed.
```

### Option B — Local server (recommended for dev)
```bash
cd DiabetesIQ_v3
python -m http.server 8080
# Open: http://localhost:8080
```

### Option C — VS Code Live Server
```
Right-click index.html → Open with Live Server
```

---

## 🧪 Run the Notebook

### Install dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Launch
```bash
# Place diabetes.csv in the same folder
cd DiabetesIQ_v3
jupyter notebook Diabetes_87pct_Model.ipynb
```

Also works in: **Google Colab**, **Jupyter Lab**, **VS Code**

---

## 🤖 Model Summary

| Property | Value |
|---|---|
| Algorithm | Gradient Boosting |
| Test Accuracy | **87.0%** |
| Cross-Val Score | 88.0% ± 5.2% (10-fold) |
| Dataset | PIMA Indians (768 samples) |
| Original Features | 8 biomarkers |
| Engineered Features | 21 total |
| Imputation | Class-wise median |

### Feature Engineering (+13 derived features)
| Feature | Type |
|---|---|
| BMI × Age | Interaction |
| Glucose × Insulin | Interaction |
| Glucose × BMI | Interaction |
| Glucose × Age | Interaction |
| DPF × Age | Interaction |
| Pregnancies × Glucose | Interaction |
| BMI ≥ 30 | Binary threshold |
| Glucose ≥ 140 | Binary threshold |
| Blood Pressure ≥ 90 | Binary threshold |
| Insulin ≥ 200 | Binary threshold |
| Age ≥ 45 | Binary threshold |
| Glucose² | Polynomial |
| BMI² | Polynomial |

---

## 🎨 UI Features
- **WanderBudget-style hero** with floating biomarker cards
- **4-step form flow** — one section per category
- Purple-pink-black dark theme with mesh gradient background
- Live progress bars, step tracker, side result panel
- Feature contribution visualization

---

## ⚠️ Disclaimer
Educational tool only. Not a clinical diagnosis. Consult a licensed physician.
