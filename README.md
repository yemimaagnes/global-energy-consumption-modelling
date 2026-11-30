
# Global Energy Consumption Modelling

A comparative forecasting framework for global energy consumption using statistical baseline models and machine learning, incorporating time-series cross-validation, independent testing, and shock-period analysis.

## Project Overview

Global energy consumption is closely associated with economic development, population growth, technological advancement, and environmental challenges. Understanding historical energy consumption patterns and developing reliable forecasting models are essential for supporting energy planning, sustainability assessment, and future energy transition strategies.

This project investigates the application of conventional statistical forecasting and machine learning approaches to predict global energy consumption. The study aims to determine whether increasing model complexity provides meaningful improvements in forecasting accuracy compared with conventional forecasting methods.

The analytical framework integrates historical energy consumption, carbon dioxide emissions, gross domestic product (GDP), and population-related indicators. In addition to forecasting, the project explores historical energy consumption trends, annual growth characteristics, and the relationship between energy consumption and carbon dioxide emissions through decoupling analysis.

## Research Methodology

The research utilizes historical global energy consumption data covering the period from 1965 to 2023. Multiple datasets are integrated through data preparation, cleaning, temporal alignment, exploratory data analysis, and feature engineering to establish a structured forecasting dataset.

The forecasting framework incorporates four lagged predictors representing historical energy consumption, economic growth, population growth, and carbon dioxide emission growth.

A total of nine forecasting models are developed and evaluated, comprising three conventional baseline models and six machine learning models.

**Baseline Models:**

- Naive Forecasting
- Drift Forecasting
- Multiple Linear Regression

**Machine Learning Models:**

- Ridge Regression
- Lasso Regression
- Elastic Net Regression
- Support Vector Regression
- Random Forest Regression
- Gradient Boosting Regression

Model development is conducted using historical observations from 1992 to 2016, while the period from 2017 to 2023 is reserved for independent testing. Five-fold time-series cross-validation is employed to evaluate model performance and optimize applicable hyperparameters while maintaining the chronological structure of the dataset.

Forecasting performance is assessed using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), Mean Absolute Percentage Error (MAPE), and the coefficient of determination (R²). The lowest mean cross-validation RMSE is established as the primary model selection criterion.

## Key Research Findings

The results demonstrate that increasing model complexity does not necessarily guarantee superior forecasting performance. Drift Forecasting achieved the lowest mean cross-validation RMSE of 5.8785 EJ, outperforming all evaluated machine learning models during the development stage.

Lasso Regression emerged as the best-performing machine learning model during cross-validation, achieving a mean RMSE of 5.9331 EJ. Meanwhile, Ridge Regression demonstrated the lowest observed independent testing RMSE of 13.0788 EJ, with a MAPE of 1.5923%.

Further analysis was conducted to investigate forecasting performance during the global disruption period of 2020–2021, associated with the COVID-19 pandemic and subsequent economic recovery. The results revealed that this period accounted for approximately 88.57%–93.60% of the total squared prediction errors across the three models included in the final assessment.

These findings emphasize the importance of considering external disruptions, model generalization, and forecasting stability rather than relying exclusively on predictive accuracy during model development.

Based on the predefined model selection criterion, Drift Forecasting is retained as the primary recommended model, while Lasso Regression provides a competitive machine learning alternative. Ridge Regression is identified as a promising candidate for further independent investigation.

## Research Limitations and Future Development

The forecasting framework is subject to several limitations, including the relatively small number of annual training and testing observations, limited explanatory variables, and the challenges associated with predicting abrupt external disruptions using historical data.

The study focuses exclusively on one-year-ahead forecasting. Therefore, the developed models cannot be directly generalized to medium-term or long-term energy consumption forecasting without further methodological development and validation.

Future research may incorporate additional economic, technological, environmental, and energy-related variables, external disruption indicators, larger datasets, and forecasting uncertainty quantification to improve model robustness and practical applicability.

## Data Sources

The research integrates historical energy consumption data with economic, population, and environmental indicators.

- World Energy Consumption Dataset
- Our World in Data (OWID)
- World Bank Open Data

## Implementation

The project is developed using Python within the Google Colab environment, primarily utilizing NumPy, Pandas, Matplotlib, and Scikit-learn.

The complete analytical workflow, source code, visualizations, model evaluation, and engineering interpretations are available in the research notebook.

[Open the Research Notebook in Google Colab](https://colab.research.google.com/github/yemimaagnes/global-energy-consumption-modelling/blob/main/Global_Energy_Consumption_Modelling.ipynb)

The required datasets must be obtained and uploaded into the Colab environment before executing the notebook.

## Disclaimer

This project is developed for academic research and exploratory energy forecasting purposes. The results should not be used as the sole basis for energy policy, infrastructure investment, or operational decision-making without further independent validation and uncertainty assessment.

## Author

**Yemima Agnes Leoni**

Research interests: Chemical Engineering, Process Safety Management, Energy Analytics, Engineering Modelling, and Machine Learning Applications in Engineering.
