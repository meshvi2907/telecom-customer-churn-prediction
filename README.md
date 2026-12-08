
# Telecom-customer-churn-prediction

A Flask web application for predicting whether a telecom customer is likely to churn based on customer usage, service plans, and account information.

## Project Overview

This project uses a pre-trained Random Forest classification model to predict customer churn. Users can enter telecom customer details through a web interface, and the application provides a prediction of whether the customer is likely to leave the service.

The project also includes data analysis, model development, Jupyter Notebook, and Power BI reports for customer churn analysis.

## Folder Structure

- app/ - Main Flask application directory
   - app.py.py - Flask application script
   - models/ - Saved model and preprocessing objects
   - templates/ - HTML templates for the web UI
   - static/ - Static files such as CSS
- data/ - Raw and processed dataset files
- notebook/ - Jupyter notebook for model exploration and development
- requirements.txt - Python dependencies

## Requirements

- Python 3.10+ (recommended)
- Packages listed in `requirements.txt`

## Installation

1. Create a virtual environment (recommended):

```bash
python -m venv venv
```

2. Activate the virtual environment:

- Windows PowerShell:

```bash
.\venv\Scripts\Activate.ps1
```

- Windows Command Prompt:

```bash
venv\Scripts\activate.bat
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the App

1. Navigate to the app directory:

```bash
cd app
```

2. Run the Flask application:

```bash
python app.py
```

3. Open your browser and go to:

```text
http://127.0.0.1:5000/
```

## Using the App

On the web page, fill in the following customer details:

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

Click **Predict** to see whether the model estimates that the customer will churn or not.

## Notes

- The application uses random_forest_model.pkl in app/models/.
- Categorical features are encoded with the saved label_encoder.pkl.
- Numeric values are scaled using standard_scaler.pkl before prediction.

## Optional Improvements

- Add input validation for numeric fields.
- Expose model performance metrics and explanation details.
- Use a production-ready WSGI server for deployment.
