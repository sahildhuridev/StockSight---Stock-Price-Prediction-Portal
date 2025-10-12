# 📈 Stock Market Price Prediction

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)  [![React](https://img.shields.io/badge/React-18-blue?logo=react&logoColor=white)](https://reactjs.org/)  [![Django](https://img.shields.io/badge/Django-5.0-green?logo=django&logoColor=white)](https://www.djangoproject.com/)  [![TensorFlow](https://img.shields.io/badge/TensorFlow-2.10-orange?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)  [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 🚀 Live Demo

🔗 Visit the Site: https://stocksight-frontend-hosted.vercel.app/

(Hosted on render — currently free-tier instance)

may need to wake up the backend: 
https://stocksight-xnzz.onrender.com/

---

## 🚀 Project Overview
This project is a **full-stack web application** that predicts the **next day’s stock closing price** using an **LSTM (Long Short-Term Memory) neural network**. It combines a **React frontend**, **Django REST Framework backend**, and **machine learning model** integration to deliver interactive predictions and visualizations for stock prices.  
<img width="1919" height="892" alt="image" src="https://github.com/user-attachments/assets/be1cad89-277e-4892-8838-564b2e99a274" />
<img width="1918" height="905" alt="image" src="https://github.com/user-attachments/assets/ab9d65f7-b84c-43ef-94ef-03ec7315318c" />
<img width="1216" height="775" alt="image" src="https://github.com/user-attachments/assets/f98400c8-c3f6-4924-8efc-5cac18e8a254" />
<img width="1570" height="844" alt="image" src="https://github.com/user-attachments/assets/460bb398-1e60-403e-ac97-5daeaf53bb6c" />

---

**Key Features:**

<img width="940" height="800" alt="image" src="https://github.com/user-attachments/assets/d1815beb-1eda-4584-9f62-571a87fc7cc8" />

- Secure **JWT-based authentication** (Access + Refresh tokens)  
- Input any stock ticker to fetch **10 years of historical stock data** from Yahoo Finance  
- Display **closing price trends** with **100-day & 200-day EMAs**  
- Predict next-day stock prices and visualize predicted vs actual prices  
- Evaluate model performance with **MSE, RMSE, and R² metrics**  

---

## 🛠️ Tech Stack
| Layer | Technology |
|-------|-----------|
| Frontend | React, Axios, Recharts |
| Backend | Django, Django REST Framework |
| Machine Learning | TensorFlow, Keras, NumPy, Pandas, Scikit-learn |
| Database | SQLite (development) / PostgreSQL (production) |
| Authentication | JWT (Access + Refresh tokens) |
| Deployment | Render (backend) + Netlify/Vercel (frontend) |

---

## 🧩 Machine Learning Model
**Model Choice:** LSTM (Long Short-Term Memory)  
- Stock prices are **time series data** → LSTM captures long-term dependencies.  
- Input: Past **100 days** closing prices  
- Architecture: 2 stacked LSTM layers + Dense layers  
- Output: **Next day closing price**  

**Model Architecture:**
```python
model = Sequential()
model.add(Input(shape=(100, 1)))
model.add(LSTM(128, activation='tanh', return_sequences=True))
model.add(LSTM(64))
model.add(Dense(25))
model.add(Dense(1))
