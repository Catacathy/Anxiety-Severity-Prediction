Name: Caterina Carantoni 
Student ID: 2883422 
Predicting Anxiety Severity Using Multiple Linear Regression

Introduction 
Anxiety is a well-known hurdle which governs the academic lifestyle. Multiple factors of psychological, financial and lifestyle nature appear to be associated with the severity of anxiety [1,2.] In this project, machine learning was facilitated to predict student anxiety severity based on social support, peer pressure, bullying, self-esteem, sleep quality and academic performance


Methods
In this work I used the ReBoot Student Stress Factors dataset [3]. This dataset contains 1,100 observations and 22 variables. The outcome variable, anxiety_level, ranges from 0 to 21. For the analysis, six predictor variables were selected: social_support, peer_pressure, bullying, self_esteem, sleep_quality and academic_performance. In the dataset there had no missing values and it was explored in Python using pandas, seaborn and matplotlib through descriptive statistics, histogram, scatterplots and Pearson correlations.
The prediction of anxiety severity was carried out by using a multiple linear regression model, which was fitted using scikit-learn. The data were randomly divided into training (80%) and test (20%) sets. The model performance on the test set was evaluated using R², mean absolute error (MAE) and root mean squared error (RMSE). Additionally, a residual-versus-predicted plot was assessed for obvious patterns. The analysis assumes rows represent independent observations.
Results
The mean anxiety score was 11.06 (SD = 6.12, median = 11). All of the six predictors were correlated with anxiety. The strongest positive correlation was with bullying (r = 0.71), while sleep quality showed a negative correlation of the same magnitude (r = −0.71). Lastly, social support was also negatively correlated (r = −0.57).

Predictor	Regression coefficient (B)
Social support	−0.251
Peer pressure	+0.471
Bullying	+1.030
Self-esteem	−0.120
Sleep quality	−1.018
Academic performance	−0.426
Table 1. Coefficients from the model fitted on the training data. Each coefficient describes a change in predicted anxiety per one-unit increase in the predictor, with the other variables held constant.
The model achieved R² = 0.661, MAE = 2.540 and RMSE = 3.567 on the test set. Thus, the model predicts 66.1% of the variation in anxiety scores and the average absolute prediction error was approximately 2.54 anxiety-score points. Bullying and peer pressure had positive fitted coefficients, whereas social support, self-esteem, sleep quality and academic performance had negative coefficients. The residual plot showed clusters and some large errors. This denotes imperfect fit for individual observations.


Summary and Conclusion
The multiple linear regression model seems to be useful, but imperfect, in predicting anxiety severity in this dataset. Higher anxiety scores were positively correlated with bullying and peer pressure, and lower scores with social support, self-esteem, sleep quality and academic performance. On that note,  though these factors are predictive associations, they cannot be regarded as evidence of causation. 
Further, there were many limitations in the described assessment: the unverified dataset origin and lack of location and education level evidence, the correlated predictors, the bounded anxiety scale, and score definitions. Consequently, the performance on this test split, by no means, cannot establish a general predictive model to other student populations.


Data, code and reproducibility
GitHub repository: https://github.com/Catacathy/Anxiety-Severity-Prediction
Dataset: ReBoot Student Stress Factors, CSV file in the repository. Analysis: Google Colab/Python with pandas, numpy, matplotlib, seaborn and scikit-learn. The runnable notebook and README (includes report) are included in the repository and final ZIP submission.


References
1.	Bala, J., Newson, J. J., & Thiagarajan, T. C. (2026). Contribution of social determinants to symptoms of generalized anxiety disorder. PLOS Mental Health, 3(3), e0000552. https://doi.org/10.1371/journal.pmen.0000552
2.	Woime, A. W. (2026). Interventions for anxiety, burnout, and resilience in university students: a systematic review with implications for mental health nursing practice. Cogent Mental Health, 5(1), 2756009. https://doi.org/10.1080/28324765.2026.2756009
3.	https://www.kaggle.com/datasets/adrinsalvador/reboot-student-stress-factors?resource=download
