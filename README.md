# MachineLearning_Project

# Health Insurance Premium Prediction

A machine learning web application built with Streamlit that predicts health insurance premiums based on user demographics, lifestyle, employment details, and health-related risk factors.

---

## Features

* Predicts estimated health insurance premium instantly
* Interactive and user-friendly web interface
* Separate ML models for young users and adults
* Automatic preprocessing and feature scaling
* Handles categorical and numerical inputs efficiently

---

## Tech Stack

* **Python**
* Streamlit
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Joblib

---

## Project Structure

```bash
├── main.py
├── prediction_helper.py
├── requirements.txt
├── artifacts/
│   ├── model_young.joblib
│   ├── model_rest.joblib
│   ├── scaler_young.joblib
│   └── scaler_rest.joblib
```

---

## Input Parameters

The application predicts insurance premiums using the following features:

* Age
* Region
* Number of Dependents
* BMI Category
* Income in Lakhs
* Insurance Plan
* Genetic Risk
* Total Risk Score
* Gender
* Employment Status
* Smoking Status

---

## Installation

Clone the repository:

```bash
git clone <your-github-repo-link>
cd <repository-folder>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
streamlit run main.py
```

The application will start locally in your browser.

---

## Machine Learning Workflow

1. User enters insurance-related details
2. Input data is preprocessed and encoded
3. Features are scaled using trained scalers
4. Age-based model selection is performed:

   * `model_young` for users below 25
   * `model_rest` for users 25 and above
5. Predicted premium is displayed instantly

---

## Dependencies

```txt
joblib
pandas
streamlit
numpy
scikit-learn
xgboost
```

---

## Future Improvements

* Deploy using Render or Vercel
* Add graphical analytics dashboard
* Improve prediction accuracy with advanced models
* Add authentication system
* Store prediction history in database

---

