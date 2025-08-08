# Classification-ML-model-based-on-Adult-Census
📌 Project Overview
This project uses the UCI Adult Census dataset to build a machine learning model that predicts whether an individual's annual income exceeds $50K. It explores demographic and employment-related features to classify income levels using various supervised learning techniques.

📊 Dataset
The dataset includes attributes such as age, education, occupation, race, and hours worked per week. It is commonly used for benchmarking classification algorithms and studying fairness in predictive modeling.

⚙️ Features
Data cleaning and preprocessing

Feature engineering (e.g., encoding categorical variables)

Model training using:
Naive Bayes - BernoulliNB
Performance evaluation using accuracy, precision, recall, F1-score

Confusion matrix and ROC curve analysis

🚀 Getting Started
Prerequisites
Make sure you have Python 3.7+ and the following libraries installed:
pip install pandas numpy scikit-learn matplotlib seaborn

Running the Project

Clone the repository:
git clone https://github.com/AK-Jeevan/Classification-ML-model-based-on-Adult-Census.git
cd Classification-ML-model-based-on-Adult-Census

Run the main script:
python income_classifier.py

📈 Evaluation Metrics
Accuracy: Overall correctness of the model

Precision & Recall: Especially important for imbalanced classes

F1-Score: Harmonic mean of precision and recall

Confusion Matrix: Breakdown of true/false positives and negatives

ROC Curve: Visual representation of model performance across thresholds

📂 Folder Structure
├── data/
│   └── adult.csv
├── notebooks/
│   └── exploratory_analysis.ipynb
├── income_classifier.py
├── README.md
📜 License
This project is open-source and available under the MIT License.
