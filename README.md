# World Bank Indicators Analysis - Brazil

This project provides a Python-based automated pipeline to extract, filter, and visualize key development indicators for Brazil using the **World Bank Group Corporate Scorecard (WB_CSC)** dataset.

## 🎯 Project Overview
The script processes historical data to generate thematic dashboards. It allows for a quick visual assessment of Brazil's progress across critical socio-economic sectors. 

The indicators are categorized into three main themes:
* **Social & Poverty**: Extreme poverty rates, social protection coverage, and educational literacy.
* **Health & Nutrition**: Food security, sanitation, and child development (stunting).
* **Infrastructure & Environment**: Access to electricity, internet connectivity, and climate-related risks.

## 🛠️ Tech Stack
* **Python 3.x**
* **Pandas**: For data cleaning, filtering, and time-series sorting.
* **Matplotlib**: For generating multi-panel (subplot) visualizations.

## 📂 Project Structure
* `WB_CSC.csv`: The source dataset containing global indicators.
* `main.py`: The analysis script that filters for Brazil and generates plots.
* `graficos_*.png`: Exported high-resolution charts for each theme.

## 🚀 How to Use
1.  **Clone the repository** and ensure you have the required libraries installed:
    ```bash
    pip install pandas matplotlib
    ```
2.  **Run the script**:
    ```bash
    python main.py
    ```
3.  **Check the Output**: The script will generate three PNG files in the root directory, each containing a vertical stack of plots corresponding to the thematic indicators.

## 📊 Sample Output Details
The visualization logic automatically handles missing data by displaying a "No data available" message within the specific subplot, ensuring the dashboard remains clean even when the World Bank dataset has gaps for specific years.
