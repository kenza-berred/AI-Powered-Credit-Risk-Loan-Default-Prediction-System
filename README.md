# AI-Powered-Credit-Risk-Loan-Default-Prediction-System

# Credit Risk Scoring System

## Project Overview
The **Credit Risk Scoring System** predicts the likelihood of loan default using an XGBoost model trained on historical loan data.

This project includes:  
- **Backend:** FastAPI + XGBoost for predictions  
- **Frontend:** React.js interface for inputting borrower data and displaying predictions  
- **Deployment:** Dockerized for consistent execution  

---

## Features
- Predict loan default probability  
- Data preprocessing: numeric scaling, categorical encoding  
- Backend API with FastAPI  
- Frontend React interface  
- Docker deployment  

---

## Project Structure
Credit Risk Scoring System/
│
├─ backend/
│ ├─ app.py # FastAPI backend
│ ├─ xgb_model.pkl # Trained XGBoost model
│ ├─ xgb_features.pkl # Feature columns for the model
│ ├─ requirements.txt # Python dependencies
│ └─ Dockerfile # Docker configuration
│
├─ frontend/
│ └─ ... # React project
│
├─ data/
│ └─ loan_10k_clean.csv # Dataset
│
├─ main.py # Training script
├─ NoteBook.ipynb # EDA and experiments
└─ README.md
