# Comprehensive Public Health Data Analysis

## Project Summary
This project provides a comprehensive data analysis of global life expectancy trends. Using a dataset from the World Health Organization (WHO), the analysis explores how public health indicators and socio-economic factors correlate with life expectancy over time. The project culminates in an interactive, geospatial visualization of the findings.

## Problem Statement / Motivation
Public health data is often complex and messy, requiring robust cleaning and sophisticated analysis to derive meaningful insights. This project addresses the following key questions:
- What are the long-term trends in life expectancy?
- How do socio-economic factors like GDP, schooling, and immunization rates correlate with life expectancy?
- How does life expectancy differ between developed and developing countries?
- What are the geographical patterns of life expectancy globally?

## Data Source
The dataset used is the **"Life Expectancy (WHO)"** from Kaggle, containing data for various countries from 2000 to 2015.
- **Link:** [https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

## Methodology
The project follows a rigorous data science methodology, from raw data to actionable insights:
1.  **Advanced Data Cleaning:** The dataset was meticulously cleaned to handle a high volume of missing values using robust imputation techniques such as group-based mean imputation and forward-filling.
2.  **Exploratory Data Analysis (EDA):** The cleaned data was analyzed to identify trends, distributions, and relationships.
3.  **Time-Series Analysis:** A time-series analysis was performed to visualize the progression of life expectancy for different country statuses over the years.
4.  **Correlation Analysis:** A correlation matrix was generated to quantify the relationships between life expectancy and key indicators like GDP, schooling, and immunization rates.
5.  **Geospatial Visualization:** An interactive choropleth map was created using **GeoPandas** and **Folium** to visualize life expectancy by country, providing a powerful geographical context to the data.

## Key Findings & Visualizations
- Life expectancy has shown a steady increase over time, with a significant gap between developed and developing nations.
![Life Expectancy Time Series](Visualizations/life_expectancy_time_series.png)

- There is a strong positive correlation between life expectancy and both GDP and schooling.
![Correlation Heatmap](Visualizations/correlation_heatmap.png)

- Schooling shows a clear positive linear relationship with life expectancy.
![Schooling and Life Expectancy Regression Plot](Visualizations/schooling_regression.png)

- The choropleth map reveals a clear geographical pattern, with higher life expectancy concentrated in North America, Europe, and Australia.
(Note: The interactive map is saved as `life_expectancy_map.html` in the `visualizations` folder and cannot be embedded directly in a `README` file.)

## Technologies Used
- **Pandas:** For advanced data cleaning and manipulation.
- **NumPy:** For numerical operations and data transformation.
- **Matplotlib & Seaborn:** For static data visualization.
- **GeoPandas & Folium:** For creating and visualizing geospatial data.
- **SciPy:** For statistical analysis.

## File Structure
- `data/`: Contains the original raw data and the cleaned, processed data.
- `notebooks/`: Includes the Jupyter Notebooks for data cleaning and comprehensive analysis.
- `src/`: (Optional) Contains reusable Python functions.
- `visualizations/`: Stores all generated plots and the interactive map file.
- `README.md`: This project summary file.
- `requirements.txt`: Lists all Python libraries and their versions.
