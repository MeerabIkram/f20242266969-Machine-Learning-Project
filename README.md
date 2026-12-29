## Project Overview
Brain Stroke Prediction is a machine learning project that uses healthcare records to predict whether a patient record belongs to the stroke or no stroke category. It compares four classification algorithms and selects the best performing model based on the F2-Score. The project demonstrates data preprocessing, handles class imbalance, model training, and evaluation.


## Dataset Information

The project uses the `healthcare-dataset-stroke-data.csv` dataset.

- **Total Records:** 5,110
- **Total Columns:** 12
- **Target Variable:** `stroke`
- **Target Classes:**
  - `0` – No Stroke
  - `1` – Stroke
- **Missing Values:** 201 missing values in the BMI column.
- **Class Distribution:**
  - No Stroke: 4,861 records
  - Stroke: 249 records

The dataset contains structured healthcare information such as age, gender, hypertension, heart disease, average glucose level, BMI, work type, and smoking status.

## Machine Learning Models

Four classification algorithms are implemented and compared:

1. **Logistic Regression**
2. **Gaussian Naive Bayes**
3. **K-Nearest Neighbors (KNN)**
4. **Decision Tree**

Each model is evaluated using Stratified 5-Fold Cross-Validation.

## Model Evaluation

The models are compared using the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- F2-Score
- ROC-AUC

The model with the highest average F2-Score during cross-validation is selected for final testing on unseen test data.



## Features
- **Dataset Exploration:** Analyzes healthcare data to understand patient information, missing values, and stroke distribution.
- **Data Preprocessing:** Handles missing BMI values using median imputation and removes unnecessary ID and "Other" gender records.
- **Feature and Target Separation:** Separates input features from the target variable (`stroke`).
- **Train-Test Split:** Splits the dataset into 80% training data and 20% testing data using stratified sampling.
- **Class Imbalance Handling:** Uses SMOTE to address the imbalance between stroke and non-stroke cases during model training.
- **Multiple Machine Learning Algorithms:** Implements and compares four classification algorithms:
  - Logistic Regression
  - Gaussian Naive Bayes
  - K-Nearest Neighbors (KNN)
  - Decision Tree
- **Model Evaluation:** Uses 5-fold Stratified Cross-Validation to compare model performance.
- **Performance Metrics:** Evaluates models using Accuracy, Precision, Recall, F1-Score, F2-Score, and ROC-AUC.
- **Best Model Selection:** Selects the best-performing model based on the F2-Score.
- **Final Model Testing:** Evaluates the selected model on unseen test data.
- **Confusion Matrix:** Displays classification results for stroke and non-stroke predictions.
- **Classification Report:** Provides a detailed performance summary of the selected model.



## Project Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Load Brain Stroke Dataset]
    B --> C[Explore Dataset]
    C --> D[Data Preprocessing]
    D --> E[Remove ID and Other Gender Records]
    E --> F[Handle Missing BMI Values]
    F --> G[Separate Features and Target]
    G --> H[Split Dataset: 80% Training / 20% Testing]
    H --> I[Apply Preprocessing Pipeline]
    I --> J[Apply SMOTE to Training Data]
    J --> K[Train Four ML Models]

    K --> L[Logistic Regression]
    K --> M[Gaussian Naive Bayes]
    K --> N[K-Nearest Neighbors]
    K --> O[Decision Tree]

    L --> P[5-Fold Stratified Cross-Validation]
    M --> P
    N --> P
    O --> P

    P --> Q[Compare Model Performance]
    Q --> R[Evaluate Performance Metrics]
    R --> S[Select Best Model Based on F2-Score]
    S --> T[Evaluate on Unseen Test Data]
    T --> U[Confusion Matrix and Classification Report]
    U --> V([End])

    style A fill:#263b50,color:#fff
    style V fill:#263b50,color:#fff
    style S fill:#315b45,color:#fff
```



## Limitations

- The dataset contains structured healthcare records, not MRI or CT brain images.
- The dataset has an imbalanced distribution between stroke and non-stroke records.
- Model performance may vary on different datasets and populations.
- The predictions are experimental and are not clinically validated.
- This project is developed for educational purposes and must not be used as a substitute for professional medical assessment or diagnosis.


## Project Screenshots

### Dataset Preview
![Dataset Preview](Dataset%20preview.png)

### Exploratory Data Analysis
![EDA Visualization](Data%20Anaysis.png)

### Model Comparison
![Model Comparison](Model%20Comparison.png)

### Performance Comparison Graph
![Performance Graph](Performance%20Graph.png)

### Confusion Matrix
![Confusion Matrix](Confusion%20Matrix.png)

### Classification Report
![Classification Report](Classification%20Report.png)



## Conclusion
This project uses machine learning to predict stroke using healthcare data. It includes data cleaning, preprocessing, handling imbalanced data with SMOTE, and comparing four machine learning models. The best model is selected based on its F2-Score and tested using different performance metrics. Through this project, we learned how machine learning can be used to analyze healthcare data and make predictions.
