
Predictive Analytics for Global Space Mission Success and Costs (1957–2035)

This project is an end-to-end Machine Learning application built to analyze and predict global space mission outcomes using historical launch data from 1957 onward. The main objective was to develop a professional supervised learning system capable of predicting mission success probability and estimating mission costs.

The project began with data preprocessing and exploratory data analysis (EDA). Using Pandas, NumPy, Matplotlib, and Seaborn, the dataset was cleaned by handling missing values, removing unnecessary columns, converting date features, and extracting useful information such as launch year, month, and country from raw launch locations.

Two machine learning tasks were implemented:

Classification Task – Predict whether a space mission will succeed or fail using Logistic Regression, Random Forest, and XGBoost classifiers.
Regression Task – Predict the estimated mission cost for successful launches using Random Forest Regressor.

To ensure a professional workflow, Scikit-Learn Pipelines and ColumnTransformer were used for leakage-safe preprocessing, including:

missing value imputation,
feature scaling,
categorical encoding,
and automated transformations.

The classification models were evaluated using Accuracy, ROC-AUC Score, Classification Report, and Confusion Matrix. Regression performance was measured using MAE, RMSE, and R² Score. Hyperparameter tuning was performed using RandomizedSearchCV to improve model performance and generalization.

Finally, the trained models were integrated into an interactive Streamlit web application where users can input mission details and receive real-time predictions for mission success probability and estimated mission costs.

This project demonstrates practical skills in Data Science, Machine Learning Engineering, Feature Engineering, Model Evaluation, Hyperparameter Optimization, and ML Deployment using Python, Scikit-Learn, XGBoost, and Streamlit.
