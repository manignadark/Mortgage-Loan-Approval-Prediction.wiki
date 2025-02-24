Welcome to the Mortgage-Loan-Approval-Prediction


mortgage-loan-prediction/
│── data/                          # Stores raw & processed datasets
│   ├── raw/                       # Raw dataset (CSV, Excel, JSON)
│   ├── processed/                  # Preprocessed & cleaned dataset
│
│── notebooks/                      # Jupyter notebooks for EDA & experiments
│   ├── 1_EDA.ipynb                 # Exploratory Data Analysis
│   ├── 2_Model_Training.ipynb       # ML Model Training & Evaluation
│   ├── 3_Hyperparameter_Tuning.ipynb # Model Optimization
│
│── src/                            # Source code
│   ├── data_preprocessing.py       # Data cleaning & preprocessing
│   ├── train_model.py              # Model training script
│   ├── predict.py                  # Prediction script
│   ├── utils.py                    # Helper functions
│
│── models/                         # Stores trained models
│   ├── loan_model.pkl              # Serialized ML model
│
│── deployment/                      # Deployment-related files
│   ├── app.py                       # Flask API for predictions
│   ├── requirements.txt             # Python dependencies
│   ├── Dockerfile                   # Docker setup (optional)
│
│── reports/                         # Store reports, model performance analysis
│   ├── eda_report.pdf               # EDA report
│   ├── model_comparison.xlsx        # Performance comparison of models
│
│── README.md                        # Project documentation
│── requirements.txt                  # Python libraries needed
│── .gitignore                        # Files to ignore in Git
