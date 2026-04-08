# Weather Data Analysis

A comprehensive data analysis project analyzing weather patterns across multiple US cities with 1 million weather records spanning January-May 2024.

## 📊 Project Overview

This project performs exploratory data analysis (EDA) on weather data to uncover patterns, trends, and correlations in temperature, humidity, precipitation, and wind speed across different locations, seasons, and times of day.

## 📁 Project Structure

```
weather_data_analysis/
├── data/
│   └── weather_data.xlsx              # Raw dataset (1M records)
├── analysis.ipynb                      # Main analysis notebook
├── report/
│   └── weather_analysis_report.md     # Detailed analysis report
└── README.md                           # This file
```

## 📈 Dataset Summary

| Attribute | Details |
|-----------|---------|
| **Records** | 1,000,000 weather observations |
| **Time Period** | January 1 - May 18, 2024 |
| **Locations** | San Diego, Philadelphia, San Antonio, Dallas, New York, Chicago |
| **Features** | Temperature (°C), Humidity (%), Precipitation (mm), Wind Speed (km/h) |
| **Data Quality** | No missing values or duplicates |

## 📊 Key Statistics

| Parameter | Average | Min | Max | Std Dev |
|-----------|---------|-----|-----|---------|
| **Temperature (°C)** | 14.78 | -19.97 | 39.99 | 14.48 |
| **Humidity (%)** | 60.02 | 30.00 | 90.00 | 17.32 |
| **Precipitation (mm)** | 5.11 | 0.00 | 14.97 | 2.95 |
| **Wind Speed (km/h)** | 15.00 | 0.00 | 30.00 | 8.66 |

## 🔍 Key Findings

✅ **Temperature Trends**: Clear warming pattern from winter to spring (Jan-May)
✅ **Humidity Stability**: Consistent humidity levels around 60% throughout period
✅ **Seasonal Variation**: Summer has 32% more records than winter
✅ **Time Distribution**: More night and morning readings than afternoon/evening hours
✅ **Data Integrity**: Complete dataset with no missing or duplicate values

## 📈 Visualizations Created

1. **Daily Average Temperature Trend** - Temperature fluctuations over time
2. **Humidity Distribution** - Frequency distribution across 30-90% range
3. **Correlation Heatmap** - Relationships between weather parameters
4. **Average Temperature by Month** - Monthly progression trends
5. **Average Temperature by Season** - Seasonal temperature comparison
6. **Average Humidity by Season** - Seasonal humidity patterns
7. **Seasonal & Time-of-Day Analysis** - Distribution patterns and crosstabs

## 🛠️ Technologies Used

- **Python** 3.13.9
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical visualization
- **Jupyter Notebook** - Interactive analysis environment

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### Run Analysis
```bash
# Clone repository
git clone https://github.com/shanu-user/weather_data_analysis.git
cd weather_data_analysis

# Launch Jupyter notebook
jupyter notebook analysis.ipynb
```

### View Report
Open `report/weather_analysis_report.md` for comprehensive analysis insights and visualizations.

## 🛠️ Data Processing & Feature Engineering

### Temporal Features
- **Date & Time** - Separated datetime components
- **Hour** - For hourly pattern analysis
- **Month** - Monthly trend tracking
- **Season** - Winter, Summer, Monsoon, Post-Monsoon

### Categorical Features
- **Time-of-Day**: Morning (5-12h), Afternoon (12-17h), Evening (17-21h), Night (21-5h)
- **Temperature Category**: Cold (<15°C), Moderate (15-25°C), Warm (25-35°C), Hot (>35°C)
- **Humidity Category**: Low (<30%), Moderate (30-60%), High (>60%)

## 📋 Analysis Highlights

### Temperature Analysis
- Average temperature: **14.78°C**
- Temperature range spans ~60°C
- Clear upward trend from winter to spring
- Daily variations indicate climate dynamism

### Humidity Analysis
- Average humidity: **60.02%** (relatively consistent)
- Uniform distribution across 30-90% range
- Indicates stable atmospheric moisture levels

### Seasonal Distribution
- **Summer**: 568,232 records (56.8%)
- **Winter**: 431,768 records (43.2%)
- Distinct seasonal weather characteristics

### Time-of-Day Distribution
- **Night**: 332,983 records (33.3%)
- **Morning**: 292,315 records (29.2%)
- **Afternoon**: 208,310 records (20.8%)
- **Evening**: 166,392 records (16.7%)

## 📖 Detailed Documentation

For in-depth analysis, visualizations, and insights, refer to:
📄 **[Complete Analysis Report](report/weather_analysis_report.md)**

This comprehensive report includes:
- Detailed dataset overview and statistics
- Analysis of all 7 visualizations
- Feature engineering methodology
- Comprehensive findings and conclusions
- Recommendations for future analysis

## 💡 Use Cases

- Weather forecasting and pattern prediction
- Climate trend analysis and research
- Seasonal resource planning and allocation
- Geographic weather comparison
- Anomaly detection in weather patterns

## 🎯 Future Enhancements

- [ ] Predictive models (ARIMA, Prophet, ML algorithms)
- [ ] Location-specific deep dive analysis
- [ ] Real-time weather data integration
- [ ] Interactive dashboards (Dash/Streamlit)
- [ ] Multi-year trend analysis
- [ ] Anomaly detection system

## 📄 Files Description

| File | Description |
|------|-------------|
| `analysis.ipynb` | Main Jupyter notebook with EDA and all visualizations |
| `report/weather_analysis_report.md` | Comprehensive analysis report with detailed insights |
| `data/weather_data.xlsx` | Raw weather dataset with 1 million records |
| `README.md` | Project documentation (this file) |

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

## 📜 License

Open source project - MIT License

---

**Last Updated**: April 8, 2026  
**Data Period**: January 1 - May 18, 2024  
**Total Records**: 1,000,000