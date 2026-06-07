# 🏠 PrimeEstate - House Price Prediction

A machine learning-powered web application that predicts real estate property prices in Bengaluru based on key property features using a Random Forest model.

## 📋 Overview

**PrimeEstate** is an intelligent real estate price estimation tool built with Streamlit. It leverages machine learning to provide accurate market value predictions for residential properties in Bengaluru. The application analyzes property characteristics such as location, square footage, number of bedrooms (BHK), and bathrooms to estimate fair market prices.

## ✨ Features

- **Real-time Price Prediction**: Instant estimates based on property specifications
- **Location-based Analysis**: Support for multiple Bengaluru neighborhoods
- **Market Comparison**: Intelligent comparison with similar properties
- **Price Insights**: Visual indicators showing whether a property is underpriced, fairly priced, or overpriced
- **User-friendly Interface**: Clean, intuitive UI with organized input sections
- **Responsive Design**: Works seamlessly on different screen sizes

## 📊 Dataset

- **Source**: Bengaluru_House_Data.csv
- **Cleaned Dataset**: cleaned_df.csv
- **Features**:
  - Location (multiple Bengaluru areas)
  - Total Square Feet (property size)
  - BHK (Bedrooms, Hall, Kitchen)
  - Bathrooms
  - Price (target variable)

## 🛠️ Installation

### Prerequisites
- Python 3.7+
- pip (Python package manager)

### Setup Steps

1. **Clone or download the project**
   ```bash
   cd "House Price Prediction"
   ```

2. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify all files are present**
   - `app.py` - Main Streamlit application
   - `rf_model.joblib` - Trained Random Forest model
   - `model_columns.joblib` - Model feature columns
   - `cleaned_df.csv` - Cleaned dataset
   - `requirements.txt` - Python dependencies

## 🚀 Usage

### Running the Application

```bash
streamlit run app.py
```

The app will open in your default browser at `http://localhost:8501`

### Making a Prediction

1. **Select a Location** - Choose from available Bengaluru neighborhoods
2. **Enter Total Square Feet** - Input the property size (minimum: 300 sq ft)
3. **Select Bathrooms** - Number of bathrooms in the property
4. **Select BHK** - Number of bedrooms (Bedrooms-Hall-Kitchen configuration)
5. **Click "💰 Predict Price"** - Get the estimated market value

### Interpreting Results

- **Estimated Market Value**: The predicted price in Indian Rupees (₹)
- **Price Insight**: 
  - 🟢 **Underpriced**: Property costs less than similar homes
  - 🟡 **Fairly Priced**: Price is close to market average
  - 🔴 **Overpriced**: Property costs more than similar homes
- **Comparison Data**: Based on analysis of similar properties in the dataset

## 📁 Project Structure

```
House Price Prediction/
├── app.py                      # Main Streamlit application
├── eda.ipynb                   # Exploratory Data Analysis notebook
├── rf_model.joblib             # Trained Random Forest model
├── model_columns.joblib        # Feature columns for model input
├── Bengaluru_House_Data.csv    # Original dataset
├── cleaned_df.csv              # Preprocessed dataset
├── requirements.txt            # Python dependencies
├── design.streamlit/
│   └── config.toml            # Streamlit configuration
└── README.md                   # This file
```

## 🔧 Technologies & Libraries

| Technology | Purpose |
|-----------|---------|
| **Streamlit** | Web application framework |
| **scikit-learn** | Machine Learning (Random Forest model) |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical data visualization |
| **joblib** | Model serialization |

## 🤖 Machine Learning Model

- **Algorithm**: Random Forest Regressor
- **Training Data**: Bengaluru house dataset with location encoding
- **Features**: 
  - Numerical: total_sqft, bath, bhk
  - Categorical: location (one-hot encoded)
- **Output**: Price prediction in Indian Rupees

## 📊 Data Analysis

Exploratory Data Analysis (EDA) is available in `eda.ipynb` notebook containing:
- Data distribution analysis
- Correlation studies
- Location-based price trends
- Feature importance analysis

## 💡 How It Works

1. **Input Processing**: User inputs are collected through the Streamlit interface
2. **Feature Engineering**: Inputs are transformed into model-compatible format with one-hot encoding for location
3. **Model Prediction**: Random Forest model processes features and predicts price
4. **Market Comparison**: Similar properties are filtered based on sqft, BHK, and bathrooms
5. **Insight Generation**: Comparison with market average generates pricing insight

## 📝 Example Prediction

```
Location: Whitefield
Total Sq Ft: 1200
Bathrooms: 2
BHK: 2

Predicted Price: ₹ 78,50,000
Price Insight: 🟢 Underpriced by 8.5% compared to similar homes
```

## ⚙️ Configuration

Streamlit configuration can be customized in `design.streamlit/config.toml`:
- Theme settings
- Page layout
- Server parameters

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Model file not found | Ensure `rf_model.joblib` is in project directory |
| Data file missing | Check `cleaned_df.csv` exists |
| Port already in use | Run `streamlit run app.py --server.port=8502` |
| Dependencies missing | Run `pip install -r requirements.txt` again |

## 📌 Notes

- Prices are predicted in terms of price per square foot (multiply by 100,000 for actual rupees)
- Predictions are based on historical Bengaluru market data
- Model accuracy depends on data quality and property characteristics
- Price insights are calculated from similar properties in the dataset

## 🔄 Next Steps for Enhancement

- [ ] Add more features (age of property, amenities, etc.)
- [ ] Implement multiple model comparison
- [ ] Add data visualization dashboard
- [ ] Deploy to cloud platform (AWS, Heroku)
- [ ] Add user feedback mechanism for model improvement
- [ ] Integrate real-time data updates

## 📧 Contact & Support

For questions or issues, please refer to the project documentation or check the Streamlit console for error messages.

---

**Built with ❤️ using Machine Learning | Last Updated: May 2026**

