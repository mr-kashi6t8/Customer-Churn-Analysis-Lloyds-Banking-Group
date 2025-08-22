<body>

  <h1>📌 Customer Churn Prediction – Lloyds Banking Group (Forage)</h1>

  <h2>📖 Project Overview</h2>
  <p>
    This project was completed as part of the 
    <strong>Lloyds Banking Group Data Science Virtual Experience (Forage)</strong>.
    The goal was to <strong>predict customer churn</strong> by applying advanced machine learning 
    techniques and extracting business insights to improve customer retention.
  </p>
  <ul>
    <li>✅ Achieved <strong>95% accuracy</strong> and a <strong>ROC-AUC score of 0.88</strong> using Random Forest Classifier.</li>
    <li>✅ Developed a robust ML pipeline with preprocessing, oversampling (SMOTE), and hyperparameter tuning.</li>
    <li>✅ Performed exploratory data analysis (EDA) and visualized customer behavior trends.</li>
    <li>✅ Derived feature importance insights to guide data-driven decision-making.</li>
  </ul>

  <h2>📂 Dataset</h2>
  <ul>
    <li>Simulated dataset provided by <strong>Lloyds Banking Group (Forage)</strong>.</li>
    <li>Contains customer demographics, account details, and churn labels.</li>
    <li>Shape: <code>(6528, 22)</code> — 6,528 rows and 22 features.</li>
  </ul>

  <h2>⚙️ Project Workflow</h2>
  <ol>
    <li><strong>Data Preprocessing</strong>
      <ul>
        <li>Handled missing values</li>
        <li>Encoded categorical variables (LabelEncoder, OneHotEncoder)</li>
        <li>Feature scaling (StandardScaler)</li>
        <li>Addressed class imbalance using <strong>SMOTE</strong></li>
      </ul>
    </li>
    <li><strong>Exploratory Data Analysis (EDA)</strong>
      <ul>
        <li>Distribution plots of churn vs non-churn customers</li>
        <li>Bivariate analysis (correlation, feature interactions)</li>
        <li>Outlier detection and removal</li>
      </ul>
    </li>
    <li><strong>Model Building</strong>
      <ul>
        <li>Models used: Random Forest, Logistic Regression, XGBoost</li>
        <li>Hyperparameter tuning with GridSearchCV</li>
        <li>Evaluation metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC</li>
      </ul>
    </li>
    <li><strong>Results</strong>
      <ul>
        <li>Random Forest delivered the best results:
          <ul>
            <li>Accuracy: <span class="badge">95%</span></li>
            <li>ROC-AUC: <span class="badge">0.88</span></li>
            <li>Strong precision/recall balance for churn class</li>
          </ul>
        </li>
      </ul>
    </li>
  </ol>

  <h2>📊 Model Performance</h2>
  <table>
    <tr>
      <th>Metric</th>
      <th>Score</th>
    </tr>
    <tr>
      <td>Accuracy</td>
      <td>95%</td>
    </tr>
    <tr>
      <td>ROC-AUC</td>
      <td>0.88</td>
    </tr>
    <tr>
      <td>Precision</td>
      <td>0.97</td>
    </tr>
    <tr>
      <td>Recall</td>
      <td>0.77</td>
    </tr>
    <tr>
      <td>F1-Score</td>
      <td>0.86</td>
    </tr>
  </table>

  <h2>🚀 How to Run</h2>
  <pre><code># Clone this repository
git clone https://github.com/yourusername/lloyds-churn-prediction.git
cd lloyds-churn-prediction

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook Customer_Churn_Prediction.ipynb
</code></pre>

  <h2>📌 Tools & Libraries</h2>
  <ul>
    <li>Python (pandas, numpy, matplotlib, seaborn)</li>
    <li>scikit-learn</li>
    <li>imbalanced-learn (SMOTE)</li>
    <li>XGBoost</li>
    <li>Jupyter Notebook</li>
  </ul>

  <h2>🏆 Acknowledgment</h2>
  <p>
    This project was part of the 
    <strong>Lloyds Banking Group Data Science Virtual Experience Program</strong> 
    hosted on <a href="https://www.theforage.com/" target="_blank">Forage</a>.
  </p>

</body>
</html>
