# Liver-Disease-Prediction-Using-Machine-Learning-with-Model-Optimization-and-3D-PCA-Visualization

The notebook evaluates three primary machine learning algorithms to predict the presence of liver disease. Based on the initial comparison, **Logistic Regression** achieved the highest baseline accuracy:

* **Logistic Regression**: 0.7607
* **Support Vector Machine (SVM)**: 0.7436
* **Random Forest**: 0.7350

### Optimized Random Forest Results

Following hyperparameter tuning using `GridSearchCV`, an optimized Random Forest model was developed. The best parameters identified included a `max_depth` of 10, `n_estimators` of 200, and the use of `balanced` class weights to address data distribution.

**Final Model Metrics:**

* **Final Accuracy**: 0.7521
* **Precision (Liver Disease)**: 0.85
* **Recall (Liver Disease)**: 0.80
* **F1-Score (Liver Disease)**: 0.83

The model demonstrates strong performance in identifying positive cases (Liver Disease), though it shows lower precision (0.51) for cases without liver disease.

### Key Predictors

The feature importance analysis indicates that specific biochemical markers are the most significant indicators for the model's predictions. The most influential features include:

* **Total Bilirubin**
* **Alamine Aminotransferase**
* **Alkaline Phosphatase**
* **Albumin and Globulin Ratio**

### Data Visualization and Dimensionality

To understand the underlying structure of the dataset, a **3D Principal Component Analysis (PCA)** was performed. This reduced the multidimensional patient data into three main components (PC1, PC2, and PC3), allowing for the visualization of patient clusters based on their liver health status. Additionally, a correlation heatmap was utilized to identify relationships between numerical features, such as the strong correlation between **Total Proteins** and **Albumin**.
