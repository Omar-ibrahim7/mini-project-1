# Superstore Sales Analysis 📊

A comprehensive data analysis project analyzing Superstore sales data with data cleaning, feature engineering, and interactive visualizations.

## 📁 Project Structure

```
Mini-Project-001/
├── Data-Cleaning.ipynb                    # Data cleaning and preprocessing
├── Feature_engineering_analysis.ipynb     # Feature engineering and analysis
├── Visualization.ipynb                    # Comprehensive visualizations
├── Sample - Superstore 2019.xls          # Raw data source
├── cleaned_data.parquet                   # Cleaned dataset
├── df_cleaned.parquet                     # Processed data for analysis
├── monthly_analysis.parquet               # Monthly aggregation
├── category_analysis.parquet              # Category-level analysis
├── subcategory_analysis.parquet           # Subcategory analysis
├── discount_analysis.parquet              # Discount impact analysis
├── shipping_analysis.parquet              # Shipping days analysis
├── .gitignore                             # Git ignore file
└── README.md                              # This file
```

## 🎯 Project Objectives

1. **Data Cleaning**: Handle missing values, duplicates, and data type conversions
2. **Feature Engineering**: Create derived features (shipping days, profit margins, discount segments)
3. **Analysis**: Analyze sales and profit by:
   - Time periods (monthly, yearly, quarterly)
   - Categories and sub-categories
   - Customer segments and regions
   - Products and states
   - Discount impact
   - Shipping duration correlation

4. **Visualization**: Generate insights through charts (line plots, bar charts, pie charts, scatter plots, correlation heatmap)

## 📊 Key Insights

- **Dataset**: 9,994 orders across 4 years
- **Total Sales**: $2.3M+
- **Total Profit**: $286K+
- **Profit Margin**: ~12.5%

## 🛠️ Technologies Used

- **Python 3.14**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **PyArrow**: Parquet file handling
- **Jupyter Notebook**: Interactive analysis

## 📋 How to Use

### Prerequisites
```bash
pip install pandas numpy matplotlib pyarrow openpyxl xlrd
```

### Running the Analysis

1. **Run Data Cleaning**:
   - Open `Data-Cleaning.ipynb`
   - Execute all cells to generate `cleaned_data.parquet`

2. **Run Feature Engineering**:
   - Open `Feature_engineering_analysis.ipynb`
   - Execute all cells to generate analysis parquet files

3. **Run Visualization**:
   - Open `Visualization.ipynb`
   - Execute all cells to view charts and insights

## 📈 Main Findings

### Sales & Profit Trends
- Seasonal patterns visible in monthly data
- Profit margin varies by discount level
- Higher discounts correlate with lower profitability

### Regional Performance
- West region shows strongest performance
- Central region needs improvement focus

### Product Performance
- Top 10 products generate significant revenue
- Some loss-making products require strategic review

### Customer Segments
- Consumer segment dominates volume
- Corporate segment shows higher profit margins

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📝 License

This project is open source. Feel free to use and modify for educational purposes.

## ✉️ Contact

For questions or suggestions, please open an issue or contact the project maintainer.

---

**Last Updated**: August 2026
