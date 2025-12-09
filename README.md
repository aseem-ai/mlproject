# 🏥 Medical Premium Prediction System (End-to-End MLOps)

[![Live Demo](https://img.shields.io/badge/Demo-Live%20App-00ea08?style=for-the-badge&logo=googlechrome&logoColor=white)](https://medical-insurance-cost-predictor-lr8g.onrender.com/predictdata)
[![Deployment](https://img.shields.io/badge/Deployment-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)

[![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![Framework](https://img.shields.io/badge/Framework-Flask-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Server](https://img.shields.io/badge/Server-Gunicorn-499D74?style=flat&logo=gunicorn&logoColor=white)](https://gunicorn.org)

[![ML Library](https://img.shields.io/badge/Library-Scikit_Learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Boosting](https://img.shields.io/badge/Library-XGBoost-EB4223?style=flat&logo=xgboost&logoColor=white)](https://xgboost.readthedocs.io/)
[![Data](https://img.shields.io/badge/Data-Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Math](https://img.shields.io/badge/Math-NumPy-013243?style=flat&logo=numpy&logoColor=white)](https://numpy.org/)

[![Frontend](https://img.shields.io/badge/Frontend-HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Style](https://img.shields.io/badge/Style-CSS3_(Glassmorphism)-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Version Control](https://img.shields.io/badge/Tool-Git-F05032?style=flat&logo=git&logoColor=white)](https://git-scm.com/)
[![Editor](https://img.shields.io/badge/Editor-VS_Code-007ACC?style=flat&logo=visual-studio-code&logoColor=white)](https://code.visualstudio.com/)

> **A production-grade Machine Learning pipeline designed to predict individual medical insurance costs with high precision. Architected with modularity, scalability, and MLOps best practices in mind.**

---

## 📑 Table of Contents
- [Architecture & Design](#-architecture--design)
- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Methodology & Model Performance](#-methodology--model-performance)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Local Deployment](#-local-deployment)
- [Future Roadmap](#-future-roadmap)

---

## 🏗 Architecture & Design

This project moves beyond standard notebooks by implementing a robust **Modular Programming** architecture. The system is decoupled into independent components (Data Ingestion, Transformation, Training) orchestrated by a central pipeline.

```mermaid
graph LR
    A[Raw Data Source] --> B(Data Ingestion)
    B --> C{Train/Test Split}
    C --> D[Data Transformation]
    D --> E[Model Trainer]
    E --> F((Model Registry))
    F --> G[Inference Pipeline]
    H[Web Application / API] --> G
    G --> H
```

### Design Patterns Utilized
- **Singleton Pattern**: For configuration management across modules.
- **Factory Pattern**: Implicitly used in model selection and transformation pipelines.
- **Pipeline Pattern**: Scikit-learn `Pipeline` objects are used to ensure training and serving consistency (preventing data leakage).

---

## 🚀 Project Overview

The objective is to accurately forecast medical insurance premiums based on biometric and demographic indicators. Unlike simple linear models, this system evaluates multiple regression algorithms (Random Forest, XGBoost, Gradient Boosting) and automatically selects the highest-performing champion model for deployment.

The application is wrapped in a Flask microservice, featuring a futuristic Glassmorphism UI (CSS3) designed for modern user experience standards.

---

## ✨ Key Features
- **Production-Ready Logging**: Custom logging infrastructure tracks execution flow, facilitating rapid debugging and audit trails (`src/logger.py`).
- **Custom Exception Handling**: Robust error propagation system that captures file and line-level details (`src/exception.py`).
- **Automated Artifact Management**: Serializes and versions `preprocessor.pkl` and `model.pkl` to ensure reproducibility.
- **Hyperparameter Tuning**: Implements `GridSearchCV` to optimize model parameters dynamically.
- **Data Validation**: Ensures input schema consistency between training and inference phases.

---

## 📊 Methodology & Model Performance

### 1. Data Transformation
To ensure the model receives digestible inputs, a `ColumnTransformer` was engineered:

- **Numerical Features** (`age`, `bmi`, `children`): Imputed using median strategies and scaled via `StandardScaler` to normalize distributions.
- **Categorical Features** (`sex`, `smoker`, `region`): Encoded using `OneHotEncoder` after imputation.

### 2. Model Selection
The system trains and evaluates the following regressors:
- Random Forest Regressor  
- XGBoost Regressor  
- Decision Tree Regressor  
- Gradient Boosting Regressor  
- Linear Regression  

### 3. Results
The champion model achieved an **R² score of ~0.88** on the unseen test dataset, indicating a high degree of variance explanation.

- **Champion Model**: Gradient Boosting / Random Forest (Dynamically Selected)

---

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| Core Language | Python 3.9.6 |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-Learn, XGBoost, Dill |
| Web Framework | Flask (Jinja2 Templates) |
| Frontend | HTML5, CSS3 (Glassmorphism), JavaScript |
| Version Control | Git, GitHub |
| Environment | Conda / Virtualenv |

---

## 📂 Project Structure

A clean, component-based structure ensures maintainability and separation of concerns.

```text
├── artifacts/             # Stores serialized models and preprocessors
├── logs/                  # Execution logs
├── notebook/              # EDA and Experimentation
├── src/                   # Source Code
│   ├── components/        # Core ML Logic (Ingestion, Transformation, Training)
│   ├── pipeline/          # Orchestration (Training vs Prediction)
│   ├── utils.py           # Helper functions (Serialization, Metrics)
│   ├── logger.py          # Logging configuration
│   └── exception.py       # Error handling
├── templates/             # HTML Templates (UI)
├── app.py                 # Application Entry Point
├── setup.py               # Package Installation Script
└── requirements.txt       # Dependencies
```

---

## 💻 Local Deployment

To replicate this environment locally, follow these steps:

### 1. Clone the Repository
```bash
git clone https://github.com/aseem-ai/Medical_insurance_cost_predictor.git
cd Medical_insurance_cost_predictor
```

### 2. Environment Setup
It is recommended to use a virtual environment to avoid dependency conflicts.

```bash
conda create -p venv python=3.9 -y
conda activate ./venv
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Execute the Application
```bash
python app.py
```

Access the UI at: `http://127.0.0.1:5001/predictdata`

---

**Author:** Aseem Garg
