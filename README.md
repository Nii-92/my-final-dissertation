##ENOCH NII DODOO
#GH1020706

# my-final-dissertation

# Hospital Appointment No-Show Prediction Using Machine Learning

## About the Project

Missed hospital appointments, commonly known as *no-shows*, are a challenge for healthcare services. When patients do not attend scheduled appointments, valuable appointment slots may go unused, making it harder for other patients to access care.

This project explores how machine learning can help predict which hospital appointments are more likely to be missed. It was developed as part of my BSc Data Science, AI and Digital Business dissertation.

The main goal was to compare different machine-learning algorithms, examine ways of handling imbalanced data, and understand which factors contribute most to the model's predictions.

## Dataset

The project uses the publicly available **Medical Appointment No Shows** dataset, accessed through Kaggle.

The original dataset contains 110,527 appointment records from a Brazilian healthcare setting. It includes information such as:

- Patient age and gender
- Neighbourhood
- Scholarship status
- Health-related information
- Appointment scheduling details
- SMS reminder information
- Appointment attendance outcome

After data cleaning, 110,521 records were retained for the experiment.

## Machine-Learning Models

Six classification algorithms were developed and compared:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbours (KNN)
5. Gradient Boosting
6. XGBoost

Different approaches to handling class imbalance were also investigated:

- No resampling
- Random Oversampling
- SMOTENC
- Class weighting, where supported by the algorithm

Hyperparameter tuning was performed for all six models using RandomizedSearchCV, with five-fold patient-grouped cross-validation and Average Precision as the primary optimisation metric.

## Methodology

The experiment followed these main stages:

1. **Data cleaning:** Corrected column names, checked data quality and removed invalid records.
2. **Feature engineering:** Created scheduling features, including waiting days, scheduled hour and appointment weekdays.
3. **Exploratory data analysis:** Examined attendance patterns and relationships between appointment characteristics and no-shows.
4. **Data splitting:** Used a patient-grouped training and test split to prevent appointments belonging to the same patient from appearing in both sets.
5. **Preprocessing:** Applied categorical encoding and numerical scaling.
6. **Model comparison:** Compared six machine-learning algorithms and different imbalance-handling strategies.
7. **Hyperparameter tuning:** Tuned all six selected model configurations using five-fold patient-grouped cross-validation.
8. **Final evaluation:** Evaluated the tuned models on the untouched test set.
9. **Explainability:** Used SHAP to examine the features influencing the selected XGBoost model.

## Evaluation Metrics

Since no-show appointments represent the minority class, accuracy alone was not considered sufficient.

The following metrics were used:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision

Average Precision was used as the primary metric for model selection because it evaluates ranking performance across different precision-recall thresholds.

## Key Results

The final test-set comparison produced the following results:

| Model | Average Precision | F1-score |
|---|---:|---:|
| XGBoost | 0.3672 | 0.4473 |
| Random Forest | 0.3671 | 0.4468 |
| Gradient Boosting | 0.3669 | 0.4485 |
| Logistic Regression | 0.3406 | 0.4425 |
| KNN | 0.3244 | 0.4143 |
| Decision Tree | 0.3163 | 0.4334 |

XGBoost achieved the highest test Average Precision of 0.3672, while Gradient Boosting achieved the highest F1-score of 0.4485.

The three leading models performed very similarly, so the results do not suggest a large performance advantage for one model over the others.

The SHAP analysis identified waiting days, neighbourhood, age and scheduled appointment time among the influential predictors.

## Main Findings

The experiment suggests that appointment scheduling information contains useful predictive signals for identifying possible no-shows.

However, the results also show a trade-off between identifying more actual no-shows and incorrectly flagging patients who would attend. For example, the XGBoost model achieved a recall of 0.8196, but its precision was 0.3076.

This means the model identified many actual no-shows, but a substantial proportion of its no-show predictions were incorrect.

For this reason, the model is better viewed as a possible decision-support tool for low-risk interventions, such as appointment reminders or confirmation requests, rather than a system for automatically cancelling appointments or penalising patients.

## Tools and Technologies

The project was developed using:

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- Imbalanced-learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn

## Repository Contents

The repository contains the completed experiment notebook and its main outputs.

- `Hospital_No_Show_Prediction_Final.ipynb` – Google Colab/Jupyter notebook containing the experimental workflow.
- `Dissertation_Final_Results.zip` – Compressed folder containing the final evaluation results, tuning results, SHAP outputs and saved XGBoost model.

## Limitations

This project uses one historical, publicly available dataset. The findings may not generalise directly to other hospitals or healthcare systems.

The model identifies statistical patterns in historical appointment data and does not establish why a patient misses an appointment. Further validation, fairness assessment and local testing would be required before any real-world use.

## Conclusion

This project provided an opportunity to apply machine-learning techniques to a practical healthcare management problem. By comparing six algorithms, testing different approaches to class imbalance, using patient-grouped validation and applying SHAP explainability, the study aimed to produce a more careful and understandable assessment of appointment no-show prediction.

The results show that machine learning can provide useful predictive information, but its outputs should be interpreted carefully and used with appropriate human oversight.

---

**Project type:** Bachelor's Dissertation  
**Programme:** BSc Data Science, AI and Digital Business  
**Research area:** Machine Learning, Healthcare Analytics and Explainable AI
