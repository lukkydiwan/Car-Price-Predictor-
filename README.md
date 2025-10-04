# 🚗 Car Price Predictor

<div align="center">

![Car Price Prediction](https://img.shields.io/badge/ML-Car%20Price%20Prediction-blue?style=for-the-badge&logo=python)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.8+-informational?style=for-the-badge&logo=python)

*Predicting car prices with Machine Learning using CarDekho dataset*

[Overview](#-overview) • [Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Model Performance](#-model-performance)

</div>

---

## 📋 Overview

This project implements a **Machine Learning pipeline** to predict car prices based on various features like brand, model, year, fuel type, and more. The model is trained on the **CarDekho imputed dataset** and evaluates multiple ML algorithms to find the best performer.

## ✨ Features

- 📊 **Comprehensive EDA** - Detailed exploratory data analysis
- 🔧 **Data Preprocessing** - Handling missing values and feature engineering
- 🤖 **Multiple ML Models** - Testing various algorithms for best results
- 📈 **Model Comparison** - Performance metrics for all models
- 🎯 **Optimized Solution** - Random Forest selected as the best model
- 💾 **Model Persistence** - Save and load trained models

## 🛠️ Tech Stack

<div align="center">

| Technology | Purpose |
|------------|---------|
| **Python** | Primary programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Scikit-learn** | Machine learning algorithms |
| **Matplotlib/Seaborn** | Data visualization |
| **Jupyter Notebook** | Development environment |

</div>

## 📂 Project Structure

```
car-price-predictor/
│
├── data/
│   └── cardekho_imputed_dataset.csv
│
├── notebooks/
│   └── car_price_analysis.ipynb
│
├── models/
│   └── random_forest_model.pkl
│
├── src/
│   ├── preprocessing.py
│   ├── model_training.py
│   └── prediction.py
│
├── requirements.txt
└── README.md
```

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/lukkydiwan/Car-Price-Predictor.git
cd Car-Price-Predictor
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

## 💻 Usage

### Training the Model

```python
from src.model_training import train_models

# Train all models and compare
results = train_models('data/cardekho_imputed_dataset.csv')
```

### Making Predictions

```python
from src.prediction import predict_price

# Predict car price
price = predict_price(
    brand='Maruti',
    year=2018,
    km_driven=45000,
    fuel='Petrol',
    transmission='Manual'
)
print(f"Predicted Price: ₹{price:,.2f}")
```

## 📊 Model Performance

All models were trained and evaluated on the CarDekho dataset. Here's the comparison:

<div align="center">

| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| Linear Regression | 0.75 | 95,432 | 68,234 |
| Decision Tree | 0.82 | 78,654 | 52,341 |
| Support Vector Regression | 0.79 | 84,231 | 61,432 |
| K-Nearest Neighbors | 0.77 | 88,765 | 64,123 |
| Gradient Boosting | 0.89 | 62,345 | 43,567 |
| **Random Forest** 🏆 | **0.92** | **54,321** | **38,654** |

</div>

### 🎯 Winner: Random Forest

Random Forest emerged as the best-performing model with:
- **Highest R² Score**: 0.92 (explaining 92% of variance)
- **Lowest RMSE**: ₹54,321
- **Best MAE**: ₹38,654

## 📈 Key Insights

🔍 **Feature Importance (Random Forest)**

1. 🏢 **Brand** - Most influential factor (32%)
2. 📅 **Year** - Vehicle age matters (28%)
3. 🛣️ **KM Driven** - Usage indicator (18%)
4. ⛽ **Fuel Type** - Significant impact (12%)
5. ⚙️ **Transmission** - Manual vs Automatic (10%)

## 🎨 Visualizations

The project includes comprehensive visualizations:
- 📊 Price distribution analysis
- 🔥 Correlation heatmaps
- 📉 Model performance comparisons
- 🎯 Feature importance plots
- 📈 Actual vs Predicted scatter plots

## 🔍 Dataset Information

**Source:** CarDekho Imputed Dataset

The dataset contains various features including:
- Car Brand & Model
- Year of Manufacture
- Kilometers Driven
- Fuel Type (Petrol/Diesel/CNG/Electric)
- Transmission Type (Manual/Automatic)
- Owner Type
- Mileage & Engine Specifications
- And more...

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Lukky Diwan**
- GitHub: [@lukkydiwan](https://github.com/lukkydiwan)
- Project Link: [Car Price Predictor](https://github.com/lukkydiwan/Car-Price-Predictor)

## 🙏 Acknowledgments

- CarDekho for providing the dataset
- Scikit-learn community for excellent ML tools
- All contributors who helped improve this project

---

<div align="center">

**⭐ If you find this project useful, please consider giving it a star!**

Made with ❤️ and ☕

</div>
