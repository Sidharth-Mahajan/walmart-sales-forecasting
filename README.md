# Walmart Store Sales Forecasting

This project focuses on predicting Walmart store sales using machine learning and time series analysis techniques, based on the [Kaggle competition](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/overview).

**Problem:**

Retail sales forecasting is critical for business success. Seasonal variations can significantly impact sales, and without proper forecasting, companies risk substantial financial losses. Accurate sales prediction enables better inventory management, revenue planning, and strategic decision-making. For a major retailer like Walmart, precise forecasting directly affects stock performance and investor confidence.

**Objective:**

This project aims to develop robust predictive models for Walmart store sales forecasting. The models will help in:
- Strategic planning and decision-making
- Inventory optimization
- Revenue forecasting
- Investment planning

**Solution Benefits:**

Accurate sales forecasting provides:
- Seasonal demand identification and proactive planning
- Risk mitigation through improved stock price stability
- Enhanced revenue forecasting accuracy
- Optimized inventory management
- More effective marketing campaigns

**Dataset:**

The dataset is sourced from the [Kaggle Walmart Sales Forecasting competition](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/data). It contains:
- Weekly sales data for 45 Walmart stores
- 82 different departments
- Multiple geographic locations
- Additional features including holidays, temperature, fuel prices, CPI, and unemployment rates

Detailed data exploration and feature engineering can be found in the `STEP1_Cleaning_and_EDA.ipynb` notebook.

**Methodology:**

1. **Data Understanding and Preprocessing**
   - Data cleaning and exploratory data analysis
   - Feature engineering and selection

2. **Model Development**
   - Random Forest Regressor implementation
   - Time series analysis (ARIMA, Exponential Smoothing)

3. **Model Evaluation**
   - Weighted Mean Absolute Error (WMAE) metric
   - Performance comparison across different approaches

**Evaluation Metric:**

The project uses Weighted Mean Absolute Error (WMAE) as the primary evaluation metric, consistent with the original Kaggle competition. Holiday periods receive higher weights in the error calculation, reflecting their increased business importance.

**Results and Analysis:**

**Data Insights:**
- Significant seasonal patterns identified across different departments and stores
- Store performance varies by geographic location and store size (Types A, B, C)
- Holiday periods show markedly higher sales, with Christmas and Thanksgiving being peak periods
- Week 22 (late May) identified as unexpectedly high sales period due to school closures
- Post-holiday January sales consistently lower due to December spending patterns

**Model Performance:**
- Random Forest Regressor achieved WMAE of 1801 after feature selection
- Exponential Smoothing provided best results with WMAE of 821
- Time series models required extensive preprocessing for stationarity

**Key Findings:**
- External factors (CPI, temperature, unemployment, fuel prices) showed minimal correlation with sales
- Department and store-specific seasonal patterns require targeted approaches
- Holiday assignment in original data needs adjustment (Christmas shopping occurs primarily in week 51, not year-end) 

**Future Enhancements:**

- Advanced stationarity techniques for improved time series modeling
- Enhanced feature engineering and selection methodologies
- Integration of additional holiday data (Easter, Halloween, Back-to-School periods)
- Department-specific markdown impact analysis
- Store and department-specific model development
- Market basket analysis for demand pattern identification

## Project Structure

**Data Files:**

Raw datasets from Kaggle competition:
- `Raw Data/train.csv` - Training dataset
- `Raw Data/test.csv` - Test dataset  
- `Raw Data/features.csv` - Additional features
- `Raw Data/stores.csv` - Store information

Processed data:
- `clean_data.csv` - Cleaned and preprocessed dataset

**Analysis Notebooks:**

1. `STEP1_Cleaning_and_EDA.ipynb` - Data preprocessing, cleaning, and exploratory data analysis
2. `STEP2_Random_Forest_Regressor.ipynb` - Random Forest model implementation and feature importance analysis
3. `STEP3_Modeling_ARIMA_and_ExponentialSmoothing.ipynb` - Time series modeling approaches

**Additional Files:**
- `Walmart Sales Forecast Presentation.pdf` - Project presentation
- `metric.png` - Performance visualization
## Technologies Used

- **Python** - Primary programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Scikit-learn** - Machine learning algorithms
- **Matplotlib/Seaborn** - Data visualization
- **Statsmodels** - Time series analysis
- **Jupyter Notebook** - Development environment

## Getting Started

1. Clone this repository
2. Install required dependencies: `pip install -r requirements.txt` (if requirements.txt exists)
3. Run the notebooks in sequence:
   - Start with `STEP1_Cleaning_and_EDA.ipynb` for data exploration
   - Continue with `STEP2_Random_Forest_Regressor.ipynb` for machine learning approach
   - Finish with `STEP3_Modeling_ARIMA_and_ExponentialSmoothing.ipynb` for time series analysis

## References

- [Kaggle Competition Details](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/overview)
- [Competition Data](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/data)
- [Evaluation Metrics](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting/overview/evaluation)
 
