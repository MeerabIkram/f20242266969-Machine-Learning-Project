## Features

```mermaid

- **Dataset Exploration:** Analyzes healthcare data to understand patient information, missing values, and stroke distribution.
- **Data Preprocessing:** Handles missing BMI values using median imputation and removes unnecessary ID and "Other" gender records.
- **Exploratory Data Analysis (EDA):** Visualizes stroke distribution, age distribution, and average glucose levels.
- **Feature and Target Separation:** Separates input features from the target variable (`stroke`).
- **Train-Test Split:** Splits the dataset into 80% training data and 20% testing data using stratified sampling.
- **Feature Scaling and Encoding:** Applies StandardScaler to numerical features and OneHotEncoder to categorical features.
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
