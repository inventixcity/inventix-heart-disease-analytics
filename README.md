# Inventix Heart Disease Analytics

A comprehensive machine learning analysis of heart disease prediction using various algorithms and advanced data visualization techniques.

## 🚀 Project Overview

This project analyzes heart disease patterns using machine learning algorithms to predict the likelihood of heart disease based on various medical parameters. The analysis includes extensive data exploration, interactive visualizations, and model comparison with hyperparameter tuning.

## 📊 Features

- **Comprehensive Data Exploration**: 
  - Distribution analysis of heart disease by demographics
  - Age vs max heart rate correlation analysis
  - Chest pain type frequency analysis
  - Gender-based disease pattern analysis

- **Advanced Visualizations**: 
  - Interactive plots with modern styling using Seaborn
  - ROC curves for model evaluation
  - Correlation heatmaps
  - Feature importance visualization

- **Machine Learning Models**: 
  - Logistic Regression with hyperparameter tuning
  - Random Forest Classifier with grid search
  - K-Nearest Neighbors (KNN) with parameter optimization

- **Model Evaluation**: 
  - Cross-validation (5-fold)
  - ROC curves and AUC scores
  - Confusion matrices
  - Precision, Recall, F1-score metrics

## 🛠️ Technologies Used

- **Python 3.x**
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-learn
- **Development**: Jupyter Notebook

## 📈 Key Findings

- **Best Model**: Logistic Regression achieved highest accuracy after GridSearchCV optimization
- **Key Features**: Age, max heart rate (thalach), and slope show strong correlation with heart disease
- **Gender Analysis**: Significant patterns revealed in disease distribution between males and females
- **Age Factor**: Clear correlation between age and heart disease likelihood
- **Cross-validation Score**: Achieved consistent performance across all metrics

## 🚦 Getting Started

### Prerequisites
```bash
Python 3.7+
pip (Python package manager)
```

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/inventixcity/inventix-heart-disease-analytics.git
cd inventix-heart-disease-analytics
```

2. **Install required packages:**
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook:**
```bash
jupyter notebook heart-disease.ipynb
```

## 📁 Project Structure

```
inventix-heart-disease-analytics/
├── heart-disease.ipynb          # Main analysis notebook with all visualizations
├── heart-disease.csv           # Heart disease dataset
├── requirements.txt            # Python dependencies
├── README.md                  # Project documentation
└── .gitignore                 # Git ignore file
```

## 🔍 Analysis Highlights

### Data Visualization
- **Distribution Analysis**: Heart disease frequency across different demographics
- **Age Correlation**: Scatter plots showing relationship between age and max heart rate
- **Gender Analysis**: Comprehensive breakdown of disease patterns by sex
- **Feature Correlation**: Heatmap showing relationships between all variables

### Machine Learning Pipeline
- **Data Preprocessing**: Clean dataset with no missing values
- **Model Training**: Three different algorithms tested and compared
- **Hyperparameter Tuning**: GridSearchCV and RandomizedSearchCV for optimization
- **Model Evaluation**: Comprehensive metrics including ROC-AUC analysis

### Results
- **Logistic Regression**: Best performing model with optimized C parameter
- **Cross-validation**: Consistent performance across accuracy, precision, recall, and F1-score
- **Feature Importance**: Identified key predictors of heart disease

## 📊 Model Performance

| Model | Accuracy | Key Features |
|-------|----------|--------------|
| Logistic Regression | ~85%+ | Optimized with GridSearchCV |
| Random Forest | ~80%+ | Feature importance analysis |
| KNN | ~75%+ | Hyperparameter tuned (k-value) |

## 🎯 Future Enhancements

- [ ] Deep learning model implementation
- [ ] Feature engineering for improved accuracy
- [ ] Real-time prediction web interface
- [ ] Additional dataset integration
- [ ] Advanced ensemble methods

## 👨‍💻 Author

**Umer Fraz Ahmed**
- GitHub: [@inventixcity](https://github.com/inventixcity)
- Email: inventixcui@gmail.com
- Organization: Inventix

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Heart disease dataset contributors
- Scikit-learn community
- Seaborn visualization library
- Jupyter Notebook development team

---

**Built with ❤️ by Inventix Team**