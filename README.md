# MachineGuard ML
### Predictive Maintenance & Early Failure Detection Using Machine Learning

MachineGuard ML is a full-stack predictive maintenance platform that uses machine learning to estimate machine failure risk, identify anomalies, and explain the operating factors influencing predictions.

**Live Demo:** https://machineguard-ml.vercel.app

**Backend API:** https://machineguard-ml-api.onrender.com  

**GitHub:** https://github.com/posinasettymanjusha/Machineguard-ML

---

## Project Overview

Unexpected equipment failures can lead to production downtime, maintenance costs, and operational inefficiencies.

MachineGuard ML explores how machine learning can support predictive maintenance by analyzing machine operating parameters and estimating the likelihood of failure.

The application combines a trained Random Forest classifier, an Isolation Forest anomaly detector, and SHAP-based explainability in an interactive web platform.

## Key Features

- **Failure Risk Prediction:** Predicts machine failure risk using six operating parameters.
- **Anomaly Detection:** Identifies unusual operating patterns using Isolation Forest.
- **Explainable AI:** Uses SHAP to understand feature contributions to model predictions.
- **Machine Management:** Displays machine records and operating information.
- **Live Monitoring Simulation:** Demonstrates monitoring workflows using simulated data.
- **Model Performance Dashboard:** Presents evaluation metrics and model information.
- **Backend Integration:** Connects the React frontend to a FastAPI backend.
- **Database Integration:** Uses PostgreSQL for persistent application data.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Python, FastAPI |
| Machine Learning | Scikit-learn |
| Explainable AI | SHAP |
| Database | PostgreSQL (Neon) |
| Deployment | Vercel, Render |
| Dataset | UCI AI4I 2020 Predictive Maintenance |

## Machine Learning Approach

### 1. Random Forest Classifier

The Random Forest model estimates machine failure risk using six input features:

1. Machine type
2. Air temperature
3. Process temperature
4. Rotational speed
5. Torque
6. Tool wear

A saved decision threshold of **0.2667** is used for failure classification.

### 2. Isolation Forest

Isolation Forest is used to identify anomalous operating records and provide an additional perspective on unusual machine behavior.

### 3. SHAP Explainability

SHAP is integrated to explain the influence of operating features on model predictions.

The implementation uses TreeSHAP with the trained Random Forest model.

## Model Performance

The Random Forest classifier was evaluated on a held-out test dataset.

| Evaluation Metric | Result |
|---|---:|
| Precision | 72.73% |
| Recall | 70.59% |
| F1-score | 71.64% |
| ROC-AUC | 96.34% |
| PR-AUC | 77.68% |

These metrics describe performance on the held-out evaluation data, not guaranteed performance in an industrial environment.

## Dataset

This project uses the **UCI AI4I 2020 Predictive Maintenance Dataset**.

Dataset characteristics:

- 10,000 records
- 12 original features
- 339 machine failure records
- 3.39% failure rate

The dataset is synthetic and designed to simulate predictive maintenance scenarios.

It does not represent measurements collected from real factory equipment.

## System Architecture

```text
             User
              |
              v
     React + TypeScript
          Frontend
              |
          REST API
              |
              v
       FastAPI Backend
              |
       +------+------+
       |             |
       v             v
 Random Forest   Isolation Forest
       |
       v
    SHAP
       |
       v
 PostgreSQL Database
```

## Application Modules

| Module | Purpose |
|---|---|
| Overview | Displays platform information and machine summaries |
| Machines | Displays machine records and operating parameters |
| Predictions | Generates machine failure-risk assessments |
| Explainable AI | Explains model predictions using SHAP |
| Anomalies | Displays anomaly detection results |
| Live Monitoring | Demonstrates simulated monitoring workflows |
| Model Performance | Displays model evaluation metrics |

## Deployment

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Neon PostgreSQL |

The frontend communicates with the deployed FastAPI backend through REST API requests.

## Running Locally

### Prerequisites

- Python
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/posinasettymanjusha/Machineguard-ML.git
cd Machineguard-ML
```

### 2. Configure the backend

Navigate to the backend directory and install dependencies using its dependency file.

Configure the required database connection and application environment variables using the project's backend configuration.

Start the FastAPI application using its configured entry point.

### 3. Configure the frontend

```bash
cd frontend
npm install
```

Create a frontend `.env` file and configure the API base URL:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Use the actual backend URL and port configured in your local environment.

### 4. Start the frontend

```bash
npm run dev
```

For a production build:

```bash
npm run build
```

## Limitations

- The UCI AI4I 2020 dataset is synthetic, not real industrial sensor data.
- Model performance on this dataset does not guarantee real-world generalization.
- Live Monitoring uses simulated data rather than a physical sensor connection.
- Anomaly detection results should not be interpreted as confirmed machine failures.
- Predictions are decision-support estimates, not replacements for professional equipment inspection.

## Future Improvements

- Integration with real-time industrial sensor data.
- Evaluation using real-world equipment datasets.
- Model monitoring and periodic retraining.
- Improved anomaly detection and failure analysis.
- Scalable deployment for multiple industrial environments.

## Author

**Manjusha Posinasetty**

Computer Science Undergraduate | Software Engineering & AI/ML

- GitHub: https://github.com/posinasettymanjusha
- LinkedIn: https://www.linkedin.com/in/manjusha-posinasetty-16a0353aa/

---

*MachineGuard ML is an educational and portfolio project exploring machine learning applications in predictive maintenance.*
## Application Screenshots

![MachineGuard ML Screenshot 1](Screenshot%202026-12-02%20110023.png)

![MachineGuard ML Screenshot 2](Screenshot%202026-12-02%20110034.png)

![MachineGuard ML Screenshot 3](Screenshot%202026-12-02%20110042.png)

![MachineGuard ML Screenshot 4](Screenshot%202026-12-02%20110054.png)
