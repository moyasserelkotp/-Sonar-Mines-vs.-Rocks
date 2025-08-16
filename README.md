# 🚢 SONAR Rock vs Mine Detection

<div align="center">
<img width="847" height="628" alt="image" src="https://github.com/user-attachments/assets/d484fe10-5b1b-468b-9738-02cf21679a44" />

![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange.svg)
![Pandas](https://img.shields.io/badge/pandas-latest-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

*An advanced machine learning project for underwater object classification using SONAR data* 🌊

[Key Features](#-key-features) • [Installation](#-installation) • [Dataset](#-dataset) • [Results](#-results) • [Contributing](#-contributing)

</div>

---

## 🎯 Key Features

- 🤖 Advanced machine learning models for binary classification
- 📊 Comprehensive data analysis and visualization
- 🔍 Feature importance analysis
- 📈 Model performance evaluation
- 🧪 Cross-validation implementation

## 💻 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/sonar-rock-mine-prediction.git

# Navigate to project directory
cd sonar-rock-mine-prediction

# Install required packages
pip install -r requirements.txt
```

## 📊 Dataset Overview

<div align="center">

| Feature | Value |
|---------|--------|
| Total Samples | 208 |
| Features | 60 |
| Classes | 2 (Mine/Rock) |
| Mine Samples | 111 |
| Rock Samples | 97 |

</div>

Each feature represents the energy within a particular frequency band over a certain period.

## 🛠️ Technologies Used

- Python 3.x
- Libraries:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn
  - plotly
  - lazypredict

## 📝 Project Structure

- `sonar_rock_vs_mine.ipynb`: Main Jupyter notebook containing all the analysis and model development
- `sonar.xls`: Dataset file
- `README.md`: Project documentation
    
---


## 🔍 Analysis Performed

1. **Data Loading and Exploration**
   - Dataset shape and structure analysis
   - Statistical summary
   - Missing value check
   - Feature distribution analysis

2. **Data Visualization**
   - Correlation matrix
   - Feature distributions
   - Box plots for outlier detection
   - Class distribution visualization
   - Mean & Standard deviation plots

3. **Data Preprocessing**
   - Feature scaling using StandardScaler
   - Train-test split (80-20)

4. **Model Development**
   - Multiple models compared using LazyClassifier
   - Support Vector Machine (SVM) implementation
   - Logistic Regression with cross-validation

## 📈 Results

### Model Performance Summary

<div align="center">

| Metric | Score |
|--------|--------|
| Training Accuracy | 85% |
| Testing Accuracy | 80% |
| ROC AUC | 0.75 ± 0.06 |
| F1 Score | 0.75 ± 0.05 |

</div>

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)
*Figure 4: Model prediction performance visualization*

## 📚 Reference

Gorman, R. P., & Sejnowski, T. J. (1988). *Analysis of Hidden Units in a Layered Network Trained to Classify Sonar Targets*. **Neural Networks**, 1(1), 75–89.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by [Mohamed Yasser]

⭐ Star this repository if you find it helpful!

</div>
