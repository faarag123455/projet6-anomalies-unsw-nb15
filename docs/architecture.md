
flowchart TD
    A["UNSW-NB15 Dataset<br/>Training CSV + Testing CSV"]

    A --> B["Data Cleaning<br/>Remove ID<br/>Handle Missing and Infinite Values<br/>Remove Duplicates"]

    B --> C["Data Splitting<br/>Training / Validation / Test"]

    C --> D["Feature Engineering and Preprocessing<br/>Log Transformation<br/>StandardScaler<br/>OneHotEncoder"]

    D --> E["Prepared Feature Matrices<br/>Xtr / Xva / Xte"]

    E --> F["Unsupervised Anomaly Detection"]

    F --> G1["Mahalanobis Distance"]
    F --> G2["Isolation Forest"]
    F --> G3["One-Class SVM"]
    F --> G4["DBSCAN"]
    F --> G5["K-Nearest Neighbors"]
    F --> G6["Autoencoder"]

    G1 --> H["Threshold Calibration<br/>Normal Validation Traffic"]
    G2 --> H
    G3 --> H
    G4 --> H
    G5 --> H
    G6 --> H

    H --> I["Anomaly Scores and Predictions"]

    I --> J["Model Evaluation<br/>PR-AUC<br/>Precision / Recall<br/>F1-Score<br/>False Positive Rate"]

    E --> K["Supervised Baseline Comparison<br/>Random Forest / XGBoost"]

    K --> J

    J --> L["Security Analysis<br/>Attack Category Analysis<br/>False Positive Analysis<br/>Model Comparison"]

    L --> M["Explainability and Risk Scoring<br/>Additional Analysis"]
