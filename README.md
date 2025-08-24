# News Classification Project

This project implements a **text classification pipeline** on the AG News dataset using multiple models, including Logistic Regression, XGBoost, and a Neural Network. It also includes preprocessing, visualization of frequent words, and evaluation of model performance.

---

## Dataset

The dataset used is the **AG News Classification Dataset** from Kaggle. It contains news articles categorized into 4 classes:

- 1: World  
- 2: Sports  
- 3: Business  
- 4: Sci/Tech  

The dataset files:

- `train.csv`: Training data (120001 samples)  
- `test.csv`: Testing data (7601 samples)  

Each row contains:

1. `label` – Class index (1 to 4)  
2. `title` – News title  
3. `description` – News description  

---

###  Data Preprocessing

- Convert text to lowercase
- Remove numbers and punctuation
- Remove stopwords
- Tokenize and lemmatize text

