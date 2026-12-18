# SafePay AI – Agentic Financial Fraud Prevention & Response System

**An AI-powered payment security system that detects suspicious transactions, assesses fraud risk, and helps users make safer payment decisions.**

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-green)](https://fastapi.tiangolo.com/)
[![Machine Learning](https://img.shields.io/badge/AI-Machine%20Learning-orange)]()
[![Database](https://img.shields.io/badge/Database-SQLite-lightgrey)]()

## Project Links

- **Live Frontend Prototype:** [Open SafePay AI](https://safepay-ai-fintech-a-5eid.bolt.host)
- **Backend API Documentation:** Available at `/docs` when the backend is running.

---

## 1. Problem Statement

Digital payment platforms such as UPI have made financial transactions faster and more convenient. However, the increasing adoption of digital payments has also created opportunities for fraudulent activities, including suspicious payment requests, unauthorized transactions, impersonation, and social engineering attacks.

Traditional transaction monitoring systems often rely on predefined rules and historical patterns. These approaches may fail to identify unfamiliar fraud patterns or recognize unusual combinations of transaction signals.

Users also lack clear, real-time explanations that help them understand why a payment might be risky before authorizing it.

**The challenge:** How can we identify potentially fraudulent transactions before users lose money while providing transparent, understandable and actionable security decisions?

## 2. Proposed Solution

SafePay AI is an AI-powered financial fraud prevention and response system designed to assess payment risks before transactions proceed.

It combines machine learning-based fraud probability scoring with transparent rule-based risk detection to evaluate suspicious transaction patterns.

Instead of simply classifying transactions as fraudulent or legitimate, SafePay AI provides three decision outcomes:

- 🟢 **ALLOW:** The transaction has a low assessed risk and can proceed.
- 🟡 **VERIFY:** Suspicious signals are detected, requiring additional verification.
- 🔴 **BLOCK:** High-risk conditions trigger a payment block.

The system also maintains transaction records and confirmed user baselines to support more informed risk assessment.

## 3. ⚙️ Key Features

- **AI-Powered Fraud Detection:** Uses machine learning models to estimate transaction fraud probability.
- **Hybrid Risk Assessment:** Combines ML predictions with transparent rule-based checks.
- **Real-Time Payment Screening:** Evaluates transaction details before proceeding.
- **Three-Level Risk Decisions:** ALLOW, VERIFY and BLOCK.
- **Behavioral Risk Signals:** Evaluates unusual transaction conditions, including new devices, VPN usage, unusual locations and transaction velocity.
- **Explainable AI:** Attempts SHAP-based feature explanations with a local feature-based fallback.
- **Transaction History:** Records payment checks using SQLite.
- **User Baselines:** Maintains confirmed user baseline information for risk assessment.
- **OTP Verification Prototype:** Includes an OTP workflow for verification scenarios.

## 4. Approach & Methodology

SafePay AI follows a hybrid fraud detection approach.

### Step 1: Transaction Data Collection

The system receives payment information, including:

- User ID
- Receiver ID and receiver name
- Transaction amount
- Transaction hour
- Device and location-related signals

### Step 2: Machine Learning-Based Prediction

A fraud scoring model evaluates transaction features and estimates the probability of fraud.

Three machine learning algorithms are compared:

1. Logistic Regression
2. Random Forest
3. XGBoost

The models are evaluated using a stratified holdout dataset, and the model with the best ROC-AUC score is selected.

### Step 3: Rule-Based Risk Assessment

Transparent rules evaluate additional suspicious conditions, such as:

- New device usage
- VPN detection
- Unusual location
- High transaction amounts
- Suspicious transaction velocity

### Step 4: Hybrid Risk Decision

The ML fraud probability is combined with rule-based risk signals to generate a final payment decision.

| Decision | Meaning |
|---|---|
| ALLOW | Low assessed risk |
| VERIFY | Additional verification required |
| BLOCK | High-risk transaction blocked |

### Step 5: Explainability & Transaction Logging

The system attempts to generate SHAP-based explanations for model predictions. If SHAP cannot initialize, a feature-based fallback is used.

Transaction checks are recorded in SQLite for tracking and analysis.

## 5. System Architecture

The application consists of three main layers:

**Frontend Layer**
- Bolt-generated interactive frontend
- Payment interface and user interactions
- Risk decision presentation

**Backend Layer**
- FastAPI REST API
- Machine learning fraud scoring
- Rule-based risk assessment
- Verification workflows
- Transaction processing

**Data & ML Layer**
- Logistic Regression, Random Forest and XGBoost
- Model evaluation and selection
- SHAP-based explanations
- SQLite transaction database
- User baseline records

### Payment Processing Workflow

User Payment Request → Frontend → FastAPI Backend → ML Fraud Prediction + Rule-Based Checks → Hybrid Risk Assessment → ALLOW / VERIFY / BLOCK → Response & Transaction Logging

## 6. 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Bolt, HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn, XGBoost |
| Algorithms | Logistic Regression, Random Forest, XGBoost |
| Explainable AI | SHAP |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Database | SQLite |
| API Testing | Pytest, FastAPI Swagger UI |
| Deployment | Render |

## 7. Model Training & Evaluation

The training pipeline supports two data sources:

**Option 1: External Dataset**

Uses the first CSV file available in `ml/data/` if it contains the expected feature columns and fraud label. Standard PaySim `isFraud` and `amount` fields are supported through feature mapping, with unavailable contextual features assigned neutral values.

**Option 2: Synthetic Dataset**

If a suitable external dataset is unavailable, the pipeline generates 50,000 reproducible UPI-like transactions with a 3% fraud rate.

The models are compared using ROC-AUC on a stratified holdout set.

The selected model is saved as `ml/model.joblib`, and evaluation metrics are recorded in `ml/model_report.md`.

## 8. Getting Started

### Prerequisites

- Python 3.11
- Git
- Virtual environment support

### Installation

Clone the repository and navigate to the backend directory.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_REPOSITORY/backend
```

Create and activate a virtual environment:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Train the machine learning model:

```bash
python ml/train.py
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Open the interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

The model is also trained automatically at startup if the trained model artifact is missing.

### Running Tests

```bash
python -m pytest -q
```

## 9. Deployment

The backend is designed for deployment using Render.

Deployment process:

1. Push the project repository to GitHub.
2. Create a new Render Blueprint or Web Service.
3. Configure the backend directory as the service root.
4. Install the pinned Python dependencies.
5. Train the model during the build.
6. Launch the FastAPI application using Uvicorn.
7. Configure `ALLOWED_ORIGINS` with the frontend URL.
8. Connect the deployed backend URL to the Bolt frontend.

**Note:** The current MVP uses SQLite and in-memory OTP and velocity tracking. Render's ephemeral filesystem may reset stored transaction history and model artifacts after redeployment. Persistent storage is required for durable records.

## 10. Current Limitations

SafePay AI is a prototype and not a production-ready banking security solution.

- OTP delivery is simulated; no external SMS provider is integrated.
- In-memory OTP and velocity counters reset when the backend restarts.
- SQLite is suitable for a simple single-instance demonstration.
- Synthetic training data is used when a suitable external dataset is unavailable.
- Fraud predictions depend on the quality and representativeness of training data.
- Additional testing, security hardening, persistent storage and real-world validation are needed before production deployment.

## 11. Future Enhancements

- Integration with real-time UPI payment infrastructure through authorized APIs.
- Advanced behavioral analytics and anomaly detection.
- Persistent databases for transaction history and user profiles.
- Secure OTP delivery through an external authentication provider.
- Improved personalized risk scoring using historical user behavior.
- More advanced explainable AI and fraud investigation workflows.
- Agentic AI capabilities for assisting users with suspicious payment investigations and recommended security actions.

## 12. Project Objective

SafePay AI aims to make digital payments safer by combining machine learning, transparent risk assessment and explainable AI.

The goal is not just to detect suspicious transactions, but to help users understand potential risks and make informed payment decisions.

---

**Developed as a FinTech AI project for financial fraud prevention and response.**
