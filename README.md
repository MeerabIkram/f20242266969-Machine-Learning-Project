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
