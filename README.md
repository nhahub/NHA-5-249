# 🏭 Predictive Maintenance System

An end-to-end Machine Learning and AWS Cloud project that predicts potential machine failures using sensor readings and provides risk assessments and recommended maintenance actions through a web application.

\<p align="center">   \<a href="[https://predictive-maintenance-system-peach.vercel.app/](https://predictive-maintenance-system-peach.vercel.app/)">     \<img src="[https://img.shields.io/badge/🚀\_Explore_Live_Website-Visit_Now-6366F1?style=for-the-badge](https://img.shields.io/badge/🚀_Explore_Live_Website-Visit_Now-6366F1?style=for-the-badge)" alt="Explore Live Website">   \</a> \</p>

---

## 📌 Project Overview

Unexpected machine failures can cause production downtime, increase maintenance costs, and reduce operational efficiency.

This project uses Predictive Maintenance and Machine Learning to analyze machine sensor readings and estimate the probability of failure before it occurs.

Users can enter machine operating parameters through a web application and receive:

- 🔍 Failure Probability
- ⚙️ Failure Prediction (Failure / No Failure)
- 🚦 Risk Level (Low / Medium / High)
- 🛠️ Recommended Maintenance Action

The project combines Machine Learning, AWS Cloud Services, and Web Development to build a complete prediction workflow.

## 🎯 Project Objectives

- Build a Machine Learning model to predict potential machine failures.
- Analyze sensor readings and engineer additional features.
- Handle imbalanced data and reduce missed failure cases.
- Deploy the trained model using Amazon SageMaker.
- Build a cloud-based prediction API using AWS Lambda and API Gateway.
- Develop a user-friendly web application for machine failure prediction.

## 🧠 Machine Learning Workflow

### 1. Dataset

We used the AI4I 2020 Predictive Maintenance Dataset from the UCI Machine Learning Repository.

Dataset characteristics:

- 10,000 records.
- Machine operating and sensor measurements.
- Binary target variable: `machine_failure`.
- Approximately 3.39% failure records.

The dataset includes different machine failure modes:

- Tool Wear Failure (TWF)
- Heat Dissipation Failure (HDF)
- Power Failure (PWF)
- Overstrain Failure (OSF)
- Random Failure (RNF)

### 2. Data Preprocessing

The preprocessing stage included:

- Standardizing column names.
- Checking data quality and missing values.
- Defining `machine_failure` as the target variable.
- Excluding identifiers such as `udi` and `product_id`.
- Excluding failure-mode columns to prevent data leakage.
- Preparing the input features for model training.

### 3. Feature Engineering

We created additional features to provide the model with more information about machine operating conditions.

| Feature                    | Description                                          |
| -------------------------- | ---------------------------------------------------- |
| `temperature_difference_k` | Difference between process and air temperature       |
| `power_proxy`              | Derived feature based on rotational speed and torque |
| `wear_torque_interaction`  | Interaction between tool wear and torque             |

### 4. Data Splitting

The dataset was divided using stratified sampling.

| Dataset    | Percentage |
| ---------- | ---------: |
| Training   |        70% |
| Validation |        15% |
| Testing    |        15% |

Stratification helped maintain the failure-class distribution across the three subsets.

### 5. Model Training and Selection

We compared multiple machine learning models, including baseline Random Forest and Extra Trees, before selecting a tuned Random Forest classifier.

Hyperparameter tuning was performed using `RandomizedSearchCV` with:

- 28 candidate configurations.
- 4-fold Stratified Cross-Validation.
- Average Precision as the scoring metric.

The selected Random Forest configuration:

| Parameter           |              Value |
| ------------------- | -----------------: |
| `n_estimators`      |                500 |
| `max_depth`         |                  8 |
| `criterion`         |            entropy |
| `max_features`      |                0.8 |
| `min_samples_leaf`  |                  3 |
| `min_samples_split` |                 10 |
| `class_weight`      | balanced_subsample |

### 6. Threshold Optimization

Instead of relying on the default classification threshold of 0.50, we evaluated different thresholds using the validation set.

The selected threshold was 0.58, based on the F2-score objective, which gives greater importance to Recall.

Classification rule:

- Probability ≥ 0.58 → FAILURE
- Probability < 0.58 → NO FAILURE

### 7. Model Evaluation

The final model was evaluated on the held-out test set.

#### Confusion Matrix

|                   | Predicted No Failure | Predicted Failure |
| ----------------- | -------------------: | ----------------: |
| Actual No Failure |                 1443 |                 6 |
| Actual Failure    |                    5 |                46 |

#### Evaluation Metrics

| Metric    | Result |
| --------- | -----: |
| Accuracy  |  \~99% |
| Precision |  \~88% |
| Recall    |  \~90% |
| F1-score  |  \~89% |

Because the dataset is imbalanced, Precision, Recall, and F1-score are important alongside Accuracy when evaluating failure detection performance.

---

## ☁️ AWS Cloud Architecture

The trained model was prepared for deployment and integrated with AWS services to make predictions accessible through an API.

### Architecture Diagram

```text
                    👤 User
                       |
                       v
              🌐 Web Application
                    Vercel
                       |
                       | HTTP POST
                       v
              Amazon API Gateway
                       |
                       v
                 AWS Lambda
                Python + Boto3
                       |
                       v
          Amazon SageMaker Endpoint
                       |
                       v
            Trained Random Forest
                       |
                       v
              Prediction Response
                       |
                       v
              🌐 Web Application
```

Amazon S3 stores the model artifact used by SageMaker.

### AWS Services Used

| AWS Service                  | Purpose                                             |
| ---------------------------- | --------------------------------------------------- |
| Amazon S3                    | Stores the trained model artifact                   |
| Amazon SageMaker             | Hosts and runs the Machine Learning model           |
| SageMaker Real-Time Endpoint | Receives inference requests and returns predictions |
| AWS Lambda                   | Handles backend logic and invokes the model         |
| Amazon API Gateway           | Exposes the prediction service through an HTTP API  |
| AWS IAM                      | Manages permissions between AWS services            |

### Deployment Details

#### 1. Amazon S3

Created an S3 bucket in the `eu-north-1` (Stockholm) region and uploaded the deployment archive.

Model artifact:

`model.tar.gz`

S3 object path:

`models/predictive-maintenance/model.tar.gz`

#### 2. Amazon SageMaker

Created the following resources:

- SageMaker Model: `predictive-maintenance-model`
- Endpoint Configuration: `predictive-maintenance-config`
- Real-Time Endpoint: `predictive-maintenance-endpoint`

The endpoint was successfully deployed and tested using a real-time inference workflow.

#### 3. AWS Lambda

Created a Lambda function named:

`predictive-maintenance-api`

Configuration:

- Runtime: Python 3.12
- Handler: `lambda_function.lambda_handler`
- Region: `eu-north-1`

The function uses Boto3 to invoke the SageMaker Runtime endpoint, process the response, and handle errors.

#### 4. Amazon API Gateway

Created an HTTP API and configured the route:

`POST /predict`

API Gateway was integrated with the Lambda function. CORS was configured to allow communication with the web frontend.

API Endpoint:

`https://aoohc7ytsa.execute-api.eu-north-1.amazonaws.com/predict`

---

## 🌐 Web Application

The frontend provides an interface for users to enter machine sensor readings and receive prediction results.

### Input Parameters

The application accepts six machine parameters:

| Input                   | Description                  |
| ----------------------- | ---------------------------- |
| Type                    | Machine product quality type |
| Air Temperature (K)     | Air temperature              |
| Process Temperature (K) | Process temperature          |
| Rotational Speed (RPM)  | Machine rotational speed     |
| Torque (Nm)             | Applied torque               |
| Tool Wear (min)         | Tool wear measurement        |

### Application Workflow

1. The user enters the machine sensor readings.
2. JavaScript validates the input values.
3. The frontend sends a POST request containing JSON data to API Gateway.
4. API Gateway forwards the request to AWS Lambda.
5. Lambda invokes the SageMaker endpoint.
6. SageMaker runs the trained model and generates a prediction.
7. Lambda returns the structured response.
8. The frontend displays the prediction results.

### Prediction Results

The application displays:

- Failure Probability
- Prediction Status
- Risk Level
- Recommended Action

### Risk Assessment

The system uses separate probability ranges for risk classification.

| Failure Probability | Risk Level |
| ------------------- | ---------- |
| Below 40%           | 🟢 LOW     |
| 40% to below 70%    | 🟡 MEDIUM  |
| 70% or above        | 🔴 HIGH    |

Note: The classification threshold and risk-level boundaries serve different purposes.

For example, a failure probability of 49.23% results in:

- Prediction: NO FAILURE
- Risk Level: MEDIUM

This is because the probability is below the 58% failure threshold but falls within the Medium risk range.

### Recommended Actions

| Prediction | Recommended Action  |
| ---------- | ------------------- |
| NO FAILURE | Continue Monitoring |
| FAILURE    | Inspect Machine     |

---

## 🧪 Testing

The project was tested at multiple levels:

- Model evaluation using a held-out test dataset.
- Prediction testing with new machine readings.
- Inference service validation.
- Input validation and error handling.
- AWS integration testing.
- End-to-end testing through the web application.

Example test scenarios included normal, medium-risk, and high-risk machine conditions.

The example predictions demonstrate the system's behavior on test inputs; they should not be interpreted as proof of performance on all real-world machines.

---

## 🛠️ Technologies Used

| Category                | Technologies                |
| ----------------------- | --------------------------- |
| Programming Language    | Python, JavaScript          |
| Machine Learning        | Scikit-learn, Random Forest |
| Data Processing         | Pandas, NumPy               |
| Data Visualization      | Matplotlib, Seaborn         |
| Model Packaging         | Joblib                      |
| Development Environment | Google Colab                |
| Cloud Storage           | Amazon S3                   |
| Model Deployment        | Amazon SageMaker            |
| Backend                 | AWS Lambda, Boto3           |
| API                     | Amazon API Gateway          |
| Frontend                | HTML, CSS, JavaScript       |
| Hosting                 | Vercel                      |

---

## ⚠️ Deployment Notes

The SageMaker real-time endpoint was successfully deployed and tested. It was subsequently deleted to avoid ongoing cloud costs.

The model artifact, SageMaker model, and endpoint configuration were retained.

Before running live predictions again, the SageMaker endpoint must be recreated and brought into the `InService` state.

Until then, the frontend may not receive successful live prediction responses.

The current API configuration is intended for project demonstration. Additional authentication, restricted CORS settings, and least-privilege IAM permissions are recommended before production use.

---

## 🚀 Future Improvements

- Validate the model using real industrial machine data.
- Add model monitoring and performance tracking.
- Improve API security and authentication.
- Implement automated model retraining.
- Add prediction history and data visualization.
- Explore additional Machine Learning models and optimization techniques.
- Improve cloud deployment cost efficiency.

---

## 🎉 Final Result — Try the Website!

The project brings together Machine Learning, Cloud Computing, and Web Development in one complete Predictive Maintenance application.

Explore the final web application and try entering different machine sensor readings to see the prediction results.

\<p align="center">   \<a href="[https://predictive-maintenance-system-peach.vercel.app/](https://predictive-maintenance-system-peach.vercel.app/)">     \<img src="[https://img.shields.io/badge/🚀\_OPEN_PREDICTIVE_MAINTENANCE_WEBSITE-6366F1?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/🚀_OPEN_PREDICTIVE_MAINTENANCE_WEBSITE-6366F1?style=for-the-badge\&logo=vercel\&logoColor=white)" alt="Open Live Website">   \</a> \</p>

🔗 Website: [https://predictive-maintenance-system-peach.vercel.app/](https://predictive-maintenance-system-peach.vercel.app/)

---

## 👥 Team Members

- Abdelrahman Ahmed
- Abdelrahman Sayed
- Sama Samir
- Farida Montasser
- Mariam Mohamed
- Mariam Ashraf

---

\<p align="center">
&#x20; Built with ❤️ using Python, Machine Learning, and AWS Cloud Services.
\</p>
