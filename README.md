# 🧠 DiabetesIQ – Smart Diabetes Prediction Tool

## 🚀 Overview

**DiabetesIQ** is an intelligent web-based application that predicts the likelihood of diabetes using Machine Learning.

It allows users to input clinical biomarkers and instantly receive a **risk prediction with insights**, helping promote early awareness and preventive care.

---

## 🎯 Key Features

* 🔍 Multi-step biomarker input system (guided form)
* 📊 Real-time diabetes risk prediction
* ⚡ Gradient Boosting ML model (~87% accuracy)
* 🧬 Genetic risk analysis (Pedigree Function)
* 📈 Feature contribution breakdown
* 🎨 Modern, responsive UI design
* ⚠️ Medical disclaimer integration

---

## 🖼️ Application Preview

### 🏠 Home Screen

![Home](./assets/home.png)

### 🧪 Biomarker Input (Step-by-Step)

![Input](./assets/input.png)

### 📊 Prediction Result

![Result](./assets/result.png)

---

## ⚙️ How It Works

1. User enters 8 clinical inputs:

   * Pregnancies
   * Glucose Level
   * Blood Pressure
   * BMI
   * Insulin
   * Skin Thickness
   * Age
   * Pedigree Function

2. The system:

   * Applies feature engineering
   * Uses a trained Gradient Boosting model
   * Predicts diabetes probability

3. Output:

   * Risk percentage
   * Low/High risk classification
   * Feature importance insights

---

## 🛠️ Tech Stack

| Layer     | Technology                       |
| --------- | -------------------------------- |
| Frontend  | HTML, CSS, JavaScript            |
| Backend   | (Model via Notebook)             |
| ML Model  | Python, Scikit-learn             |
| Interface | Modern UI with responsive design |

---

## 📂 Project Structure

```bash
DiabetesIQ/
│
├── Diabetes_87pct_Model.ipynb   # Machine Learning model
├── index_v3.html                # Web interface
├── README.md                    # Documentation
```

---

## ▶️ How to Run

### Option 1: Web UI

1. Open `index_v3.html`
2. Enter biomarker values
3. Click **Analyze Risk**

---

### Option 2: ML Model

1. Open Jupyter Notebook
2. Run `Diabetes_87pct_Model.ipynb`

---

## 📊 Model Details

* Algorithm: **Gradient Boosting**
* Accuracy: ~87%
* Dataset: **PIMA Indians Diabetes Dataset**
* Features: 21 engineered features

---

## ⚠️ Disclaimer

This tool is for **educational purposes only**.
It is NOT a medical diagnosis system.
Always consult a qualified healthcare professional.

---

## 👨‍💻 Author

**Mohammad Rehan Ahmed**

---

## ⭐ Future Improvements

* Add backend integration (Flask / API)
* Deploy online (GitHub Pages / Render)
* Improve prediction visualization
* Add user authentication system

---

## 💡 Inspiration

Built to combine **Machine Learning + UI Design** into a practical healthcare awareness tool.
