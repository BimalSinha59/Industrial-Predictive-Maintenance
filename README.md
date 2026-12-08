
# Industrial Predictive Maintenance & Machine Failure Detection

A Machine Learning project that analyzes industrial sensor data to predict machine failures using Python and Scikit-learn.

## Dataset
- **Source:** [UCI AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- **Records:** 10,000
- **Features:** Temperature, rotational speed, torque and tool wear.
- **Target:** Machine Failure (0 = Normal, 1 = Failure).

## Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## Project Workflow
1. Data preprocessing and exploratory data analysis.
2. Statistical analysis and sensor correlation.
3. Feature engineering using temperature, torque and rotational speed.
4. Model development using Logistic Regression and Random Forest.
5. Model evaluation using accuracy, precision, recall, F1-score and confusion matrix.
6. Feature importance analysis and classification threshold optimization.

## Model Performance

**Random Forest — Final Test Results**

| Metric | Score |
|---|---:|
| Accuracy | 98% |
| Failure Precision | 0.75 |
| Failure Recall | 0.74 |
| Failure F1-score | 0.74 |

Validation F1-score: 0.8119  
Selected threshold: 0.50

## Key Learnings
- Industrial sensor data analysis
- Statistical analysis and feature engineering
- Imbalanced classification
- Supervised machine learning
- Model evaluation and threshold optimization

## Project Structure
```text
Industrial-Predictive-Maintenance/
├── data/
├── plots/
├── predictive_maintenance.ipynb
├── README.md
└── .gitignore
```

## How to Run

```bash
git clone https://github.com/BimalSinha59/Industrial-Predictive-Maintenance.git

cd Industrial-Predictive-Maintenance

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

jupyter notebook
```

Download the dataset from UCI and place `ai4i2020.csv` inside the `data/` folder.

## Future Improvements
- Time-series forecasting
- Anomaly detection
- Remaining Useful Life (RUL) prediction
- Real-time machine monitoring

**Dataset:** UCI Machine Learning Repository  
**Project Focus:** Industrial Analytics | Predictive Maintenance | Machine Learning
