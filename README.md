# CreditSense – Explainable Credit Risk Assessment System

CreditSense is a machine learning–based credit risk assessment project that predicts whether a loan applicant is likely to default. It is designed to support more informed lending decisions by combining risk prediction with model explainability.

The project frames credit risk assessment as a **binary classification** problem using the `loan_status` target.

## Key Features

- **Credit risk prediction:** Estimates the likelihood that an applicant will default on a loan.
- **Machine learning models:** Uses Logistic Regression as a baseline model and XGBoost Classifier as the advanced model.
- **Explainable AI:** Uses SHAP (SHapley Additive exPlanations) to help explain how input features contribute to a prediction.
- **Probability calibration:** A calibration step can be used to make predicted probabilities more reliable.
- **Risk classification:** Uses a decision threshold to convert a predicted probability into a risk category, such as **High Risk** or **Low Risk**.
- **API layer:** FastAPI provides an interface for sending applicant information to the prediction system.
- **Web interface:** An HTML frontend allows users to interact with the system.
- **Deployment:** The application is intended to be hosted on Render.

> **Important:** Keep only the features above that are implemented and working in the current repository. In particular, verify that SHAP explanations, probability calibration, threshold selection, and the deployed application are functional before presenting them as completed features.

## Machine Learning Approach

The project uses two predictive algorithms:

| Model               | Role                          |
| ------------------- | ----------------------------- |
| Logistic Regression | Baseline classification model |
| XGBoost Classifier  | Advanced classification model |

SHAP, probability calibration, and threshold optimization are supporting techniques; they are **not separate machine learning models**.

### Prediction Workflow

1. Collect the applicant's input details.
2. Apply the same preprocessing and feature transformations used during model training.
3. Pass the processed features to the selected trained model.
4. Obtain the predicted probability of loan default.
5. Apply the configured classification threshold to assign a risk category.
6. Where implemented, generate a SHAP explanation to show which features influenced the prediction.
7. Return the prediction and relevant explanation through the API and frontend.

### Risk Categories

The predicted probability is compared with a decision threshold:

- **High Risk:** The predicted probability meets or exceeds the configured threshold.
- **Low Risk:** The predicted probability is below the configured threshold.

The threshold should be selected using validation data and the project's evaluation objectives. It should not be described as a universal lending rule.

## Dataset

The project was discussed using a dataset containing **32,581 rows and 12 columns**, with `loan_status` as the target variable.

- **Problem type:** Binary classification
- **Target column:** `loan_status`
- **Purpose:** Predict loan default risk from applicant and loan-related information

Add the original dataset source and its license here before publishing the repository. Do not upload private, restricted, or otherwise unauthorized data.

## Explainable AI with SHAP

SHAP helps interpret model predictions by estimating how individual input features contribute to a prediction.

It can be used to provide:

- **Global explanations:** Which features have the greatest influence across the dataset.
- **Local explanations:** Which features contributed to an individual applicant's prediction.

SHAP explains model behaviour; it does not establish that a feature causes loan default.

## Model Evaluation

Report the evaluation results obtained from your actual test set. Suitable classification metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

For credit risk assessment, precision and recall should be considered alongside the cost of false-positive and false-negative predictions. Add your actual metric values and explain the selected decision threshold once they have been verified.

## Technology Stack

- **Language:** Python
- **Machine Learning:** Scikit-learn, XGBoost
- **Explainable AI:** SHAP
- **Backend API:** FastAPI
- **Frontend:** HTML
- **Deployment:** Render
- **Data handling:** Add the libraries actually used in the project, such as Pandas and NumPy, if applicable.

## Project Structure

The exact file and folder names should match the repository. A possible structure is:

```text
CreditSense-Credit-Risk-Assessment/
├── app/
│   ├── main.py
│   └── ...                 # API and application modules
├── models/
│   └── ...                 # Saved model and preprocessing artifacts
├── frontend/
│   └── ...                 # HTML files and static assets
├── notebooks/
│   └── ...                 # Exploration and model development
├── requirements.txt
├── README.md
└── ...
```

Remove folders that do not exist and replace this example with the actual repository structure.

## Installation and Setup

The commands below are a general Python setup. Adjust the application entry point and environment variables to match the repository.

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd CreditSense-Credit-Risk-Assessment
   ```
2. Create and activate a virtual environment:

   **Windows**

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   **macOS / Linux**

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
4. Start the API (replace `app.main:app` if your FastAPI application uses a different module path):

   ```bash
   uvicorn app.main:app --reload
   ```
5. Open the local API documentation:

   ```text
   http://127.0.0.1:8000/docs
   ```

If the project uses a different startup command, model path, or configuration, update these instructions before publishing.

## API

Document the endpoints that actually exist in the application. For each endpoint, include its HTTP method, path, required input fields, response format, and an example request/response.

| Method | Endpoint                 | Description                                |
| ------ | ------------------------ | ------------------------------------------ |
| —     | Add implemented endpoint | Add its actual purpose and request details |

Do not publish a sample endpoint as though it already exists.

## Deployment

The application is intended for deployment on **Render**. Configure the service using the repository's actual start command, install dependencies from `requirements.txt`, and provide any required environment variables.

Add the live application URL here after deployment:

`<YOUR_RENDER_DEPLOYMENT_URL>`

Never commit API keys, passwords, or other secrets. Store deployment secrets in the hosting provider's environment-variable settings.

## Limitations

- Predictions depend on the quality, coverage, and representativeness of the training data.
- A model prediction is an estimate, not a guarantee that an applicant will or will not default.
- SHAP explanations describe the model's behaviour and should not be interpreted as causal proof.
- A real lending decision requires appropriate validation, fairness checks, governance, and human oversight.

## Future Improvements

Possible extensions, if they are not already implemented, include:

- More extensive model and threshold comparison.
- Monitoring for changes in data and model performance.
- Fairness and bias evaluation.
- Improved input validation and API error handling.
- Clearer applicant-level explanations.

## Disclaimer

CreditSense is an educational machine learning project. It is not a substitute for a regulated credit-scoring process or professional financial assessment. It should not be used as the sole basis for real lending decisions.
**Your Name**

Add your preferred contact or portfolio links he
