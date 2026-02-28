# 🌿 GreenGuard Anomaly AI
### **Industrial Process Monitoring & Early Warning System**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20+-orange.svg)](https://tensorflow.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.54+-red.svg)](https://streamlit.io/)
[![Gemini AI](https://img.shields.io/badge/GenAI-Gemini--Pro-purple.svg)](https://ai.google.dev/)

---

## 📌 Project Overview
**GreenGuard AI** ek advanced anomaly detection system hai jo industrial sensor data ka analysis karta hai. Iska main maqsad machine mein aane wali gadbad (excursions) ko **48 ghante pehle** identify karna hai taaki proactive maintenance ho sake.

---

## 🚀 Key Features
- **Multi-Model Ensemble**: Isolation Forest, Autoencoders, aur LSTM forecasting ka use karke high accuracy alerts.
- **Early Warning Analysis**: Sensor data ko 48-hour window mein analyze karke aane wale khatre ka rank batata hai.
- **Gemini Chat Agent**: Google Gemini AI se powered agent jo reports summarize karta hai aur real-time insights deta hai.
- **Interactive Dashboards**: Streamlit based UI jahan live data aur anomaly scores dekhe ja sakte hain.

---

## 🏗️ Architecture & Best Practices
System ko modular banaya gaya hai taaki ye industry standards par khara utre:

| File | Purpose |
| :--- | :--- |
| `config.py` | Centralized hyperparameter aur thresholds management. |
| `ml_detection.py` | Implementation of advanced ML models like LSTM and Autoencoders. |
| `visualization.py` | Generation of time-series plots aur anomaly score dashboards. |
| `main.py` | Automated production pipeline execution. |

---

## 🛠️ Installation & Setup

### 1. Repository Setup
```bash
git clone [https://github.com/Aashiskr/GreenGuard-Anomaly-AI.git](https://github.com/Aashiskr/GreenGuard-Anomaly-AI.git)
cd GreenGuard-Anomaly-AI
