# ❤ Heart Disease Prediction – Decision Tree & Random Forest

This project is part of my AI & ML Internship at **Elevate Labs**.  
In this task, I used Decision Tree and Random Forest algorithms to predict the presence of heart disease based on medical attributes.


# Dataset
- **Source**: Heart Disease Dataset (1025 rows, 14 features)
- **Target Variable**: `target`
  - `0` → No heart disease
  - `1` → Heart disease present
- **Features**: age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal


#  Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- Google Colab

# Steps Performed
1. **Loaded dataset** and explored structure
2. **Checked for missing values** → none found
3. **Split features (`X`) and target (`y`)**
4. **Train-Test Split** (80% train, 20% test)
5. **Trained Decision Tree Classifier**
6. **Detected Overfitting** (100% training accuracy)
7. **Limited Tree Depth** to improve generalization
8. **Trained Random Forest Classifier**
9. **Evaluated model** using:
   - Accuracy
   - Cross-validation
   - Feature importance



# Model Performance

| Model                  | Train Accuracy | Test Accuracy | Avg CV Score |
|------------------------|----------------|---------------|--------------|
| Decision Tree          | 100%           | 98.53%        | -            |
| Decision Tree (max_depth=4) | 88.29%     | 80%           | -            |
| Random Forest          | -              | 98.53%        | 99.7%        |


# Top 5 Important Features (Random Forest)
1.  Chest pain type
2.  Number of major vessels
3.  Maximum heart rate achieved
4.  ST depression induced by exercise
5.  Thalassemia type

