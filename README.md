Predicting Anxiety Severity Using Multiple Linear Regression
Project Overview
This project investigates if social, psychological, and academic factors can predict anxiety severity among students using multiple linear regression in Python.

Dataset
The ReBoot Student Stress Factors dataset contains 1,100 observations and 22 variables.

There is one dependent variable and 21 independent variables.
The dependent variable is anxiety_level, ranging from 0 to 21.

Of the 21 independent variables, 6 were selected:

Social support
Peer pressure
Bullying
Self-esteem
Sleep quality
Academic performance
Python Libraries

For the analysis, I used the following libraries:

pandas
numpy
matplotlib
seaborn
scikit-learn

The analysis was performed on Google Colab.

This work includes:

Descriptive statistics
Anxiety distribution visualisation
Correlation analysis
Scatterplots
Multiple linear regression
Model evaluation
Residual analysis

Results
The multiple linear regression model was trained using 80% of the observations and evaluated using the remaining 20%.

Test-set performance:

R² = 0.661
MAE = 2.540
RMSE = 3.567
The results suggest that the selected variables provide useful information for predicting anxiety severity within this dataset.

Limitations
The analysis identifies associations rather than causal relationships.

The residual plot showed some clustering and large prediction errors.

Dataset provenance and variable coding should be verified before drawing conclusions about real student populations.

Author
Caterina Karantoni

Individual Python Project

