# Medical Insurance Cost Prediction

## 📌 Project Overview  
This project aims to **predict medical insurance charges** based on key attributes such as **age, BMI, smoking habits, number of children, sex, and region**.  
By building and comparing multiple machine learning models, we identify the factors that most influence medical insurance costs and provide accurate premium predictions.  

---

## 🎯 Objectives  
- Analyze the dataset using **Exploratory Data Analysis (EDA)** to gain insights.  
- Understand the impact of factors like **smoking, BMI, and age** on insurance charges.  
- Build and compare **multiple regression models** to find the best-performing one.  
- Predict insurance premiums for new customer data.  

---

## 📂 Dataset  
- **Attributes**:
  - `age` → Age of the person  
  - `sex` → Gender (male/female)  
  - `bmi` → Body Mass Index  
  - `children` → Number of dependent children  
  - `smoker` → Smoking status (yes/no)  
  - `region` → Residential area  
  - `charges` → Target variable, representing medical insurance cost  

---

## 🧩 Data Preprocessing  
- **Handling missing values**  
- **Label Encoding** for categorical variables (`sex`, `smoker`, `region`)  
- **Outlier detection** and removal for `bmi` and `charges`  
- **Feature scaling** (used only for **Linear Regression** and **KNN**)  

---

## 📊 Exploratory Data Analysis (EDA)  
- **Univariate Analysis** → Distribution of numeric and categorical features  
- **Bivariate & Multivariate Analysis** → Relationship between independent variables and `charges`  
- **Correlation Heatmap** → Identifying the strongest predictors  

### **Key Insights**  
- **Smokers** have significantly **higher insurance charges**.  
- **BMI** and **age** are positively correlated with insurance cost.  
- Number of **children** and **region** have less impact.  

---

## 🤖 Machine Learning Models Used  
| **Model**           | **R² Score** |
|----------------------|-------------|
| Linear Regression    | ~0.80       | 
| Decision Tree        | ~0.62       |
| Random Forest        | **~0.86**   |
| KNN                  | ~0.70       |
| XGBoost              | ~0.85       |

> **Randam Forest** performed the best and was selected as the **final model**.   

---

## 📈 Results & Conclusion  
- **Random Forest** gave the **highest accuracy** among all tested models.  
- **Smoking status** is the **most influential** factor affecting charges.  
- The model can help **insurance companies** set fair premiums and **customers** estimate their costs.  

---

## 🛠️ Tech Stack  
- **Languages**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost  
- **Tools**: Jupyter Notebook / VS Code  

---

## Run the notebook
jupyter notebook Insurance_cost_prediction.ipynb
