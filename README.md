# 🔥 Forest Fire Weather Index Prediction

A Machine Learning-based web application that predicts the **Forest Fire Weather Index (FWI)** using environmental and weather parameters. The application is built with **Python, Flask, Scikit-Learn**, and deployed on **AWS Elastic Beanstalk**.

## 🌐 Live Demo

http://forest-fire-fwi-app-env.eba-fy2j9xm6.ap-south-1.elasticbeanstalk.com

---

## 📌 Project Overview

Forest fires can cause significant environmental and economic damage. This project uses a trained machine learning model to estimate the Forest Fire Weather Index (FWI), helping assess fire risk based on weather and environmental conditions.

Users can enter parameters such as temperature, humidity, wind speed, rainfall, and fire-weather indicators to receive real-time FWI predictions.

---

## ✨ Features

* Real-time Forest Fire Weather Index prediction
* Interactive Flask web interface
* Machine Learning model using ElasticNet Regression
* Data preprocessing and feature scaling
* Cloud deployment using AWS Elastic Beanstalk
* User-friendly prediction form

---

## 🛠️ Tech Stack

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Scikit-Learn
* Flask

### Cloud Platform

* AWS Elastic Beanstalk

### Frontend

* HTML
* CSS

---

## 📂 Project Structure

```text
forest-fire-weather-index-prediction/
│
├── .ebextensions/
├── elasticnet-regression/
│   ├── model_training.ipynb
│   ├── elasticnetreg.ipynb
│   ├── scaler.pkl
│   └── ridge.pkl
│
├── templates/
│   ├── home.html
│   └── index.html
│
├── application.py
├── requirements.txt
└── README.md
```

---

## 📊 Input Parameters

The model uses the following features:

* Temperature
* Relative Humidity (RH)
* Wind Speed
* Rainfall
* FFMC
* DMC
* ISI
* Region
* Fire Class

---

## 🚀 Deployment

The application is deployed on AWS Elastic Beanstalk and accessible through a public cloud endpoint.

---

## 📈 Machine Learning Workflow

1. Data Collection & Cleaning
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Feature Scaling
5. Model Training using ElasticNet Regression
6. Flask Web Application Development
7. AWS Deployment

---

## 🎯 Future Improvements

* Fire Risk Classification Dashboard
* Interactive Data Visualizations
* Real-time Weather API Integration
* Docker Containerization
* CI/CD Pipeline Deployment

---

## 👩‍💻 Developer

**Anjali Sharma**
B.Tech Computer Science Engineering
Aspiring Data Scientist | Machine Learning Enthusiast
