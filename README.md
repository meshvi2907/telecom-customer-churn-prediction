# Telecom Customer Churn Prediction

A machine learning web application that predicts whether a telecom customer is likely to leave a service based on customer usage, account details, and service plans.

## Project Overview

This project uses a pre-trained Random Forest classification model to predict customer churn. Users can enter customer information through a Flask-based web interface and receive a churn prediction.

The project also includes the original dataset, processed data, saved machine learning models, and a Jupyter Notebook for data analysis and model development.

## Features

- Customer churn prediction using a Random Forest model
- Interactive Flask web application
- Saved machine learning and preprocessing models
- Customer data analysis and visualization
- Jupyter Notebook for model development
- Organized dataset structure

## Project Structure

```text
telecom-customer-churn-prediction/
├── app/
│   ├── models/
│   ├── static/
│   ├── templates/
│   └── app.py
├── assets/
├── data/
│   ├── raw/
│   └── processed/
├── notebook/
├── static/
├── templates/
├── README.md
└── requirements.txt
## Requirements

- Python 3.10 or above
- Packages listed in `requirements.txt`

## Installation

1. Clone the repository:

```bash
git clone https://github.com/meshvi2907/telecom-customer-churn-prediction.git
cd telecom-customer-churn-prediction
```

2. Create a virtual environment:

```bash
python -m venv venv
```

3. Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

4. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the Application

From the project root directory, execute:

```bash
python app/app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## Customer Input Features

The application accepts the following customer details:

- International Plan
- Voice Mail Plan
- Account Length
- Number of Voicemail Messages
- Total Day Minutes
- Total Day Calls
- Total Evening Minutes
- Total Evening Calls
- Total Night Minutes
- Total Night Calls
- Total International Minutes
- Total International Calls
- Customer Service Calls

Click the **Predict** button to get the churn prediction.

## Machine Learning Models

The application uses the following saved files:

- `random_forest_model.pkl` - Trained Random Forest model
- `label_encoder.pkl` - Categorical feature encoding
- `standard_scaler.pkl` - Numerical feature scaling
- `neural_network_model.keras` - Saved neural network model
- `neural_network_model.json` - Neural network architecture

## Dataset

The `data/` directory contains the original telecom customer dataset, raw training and testing data, and processed training and testing datasets.

## License

This project is available for educational and learning purposes.
