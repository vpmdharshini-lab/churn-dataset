Project Title

Customer Churn Prediction and Exploratory Data Analysis (EDA) using Python

Project Description

This project creates a synthetic customer dataset and performs exploratory data analysis (EDA) to understand customer churn behavior.

Customer churn refers to customers who stop using a company's products or services. The dataset contains customer demographic and banking-related information such as age, balance, credit score, salary, and account activity.

The project:

Generates 100,000 customer records
Creates churn labels using predefined business rules
Performs data cleaning and preprocessing
Visualizes customer behavior using charts
Analyzes factors influencing churn
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Dataset Features
Column	Description
Customer_ID	Unique customer identifier
Age	Customer age (18–70)
Gender	Male or Female
Tenure	Number of years with the company
Balance	Account balance
CreditScore	Customer credit score
EstimatedSalary	Estimated annual salary
NumOfProducts	Number of products used
IsActiveMember	Whether customer is active
Churn	Target variable (0 = No Churn, 1 = Churn)
Churn Logic

A customer is marked as churned (1) if any of the following conditions are true:

Balance is less than ₹50,000 and customer is inactive.
Credit score is below 400 and tenure is less than 3 years.
Customer has only one product and is inactive.

Otherwise, the customer is marked as non-churned (0).

Data Preprocessing
Missing Value Check
data.isnull().sum()

The dataset contains no missing values.

Encoding Categorical Variables

Gender:

Male → 0
Female → 1

IsActiveMember:

No → 0
Yes → 1
data["Gender"] = data["Gender"].map({"Male":0,"Female":1})
data["IsActiveMember"] = data["IsActiveMember"].map({"No":0,"Yes":1})
Exploratory Data Analysis
1. Age Distribution
<img width="793" height="571" alt="Screenshot 2026-06-04 202917" src="https://github.com/user-attachments/assets/00a8b30c-b2e2-4792-b9ab-7f6c71298388" />


Histogram showing customer age distribution.

plt.hist(data["Age"])

Purpose:

Understand customer age spread.
Identify dominant age groups.
2. Churn Count
<img width="756" height="570" alt="Screenshot 2026-06-04 202931" src="https://github.com/user-attachments/assets/c9bb63e8-579d-41d6-a579-c5c191a40d93" />


Bar chart showing:

Churned Customers
Non-Churned Customers
data["Churn"].value_counts().plot(kind='bar')

Purpose:

Understand class distribution.
3. Churn Percentage
<img width="540" height="491" alt="Screenshot 2026-06-04 203002" src="https://github.com/user-attachments/assets/5dbf9af4-9b69-4611-81ca-2277c696dd82" />


Pie chart showing churn percentage.

data["Churn"].value_counts().plot(kind='pie')

Purpose:

Visualize churn ratio.
4. Balance vs Churn
<img width="775" height="556" alt="Screenshot 2026-06-04 203015" src="https://github.com/user-attachments/assets/1d6c05b1-94d5-4d8c-b47c-379226f666de" />


Scatter plot between account balance and churn.

plt.scatter(data["Balance"], data["Churn"])

Purpose:

Observe relationship between balance and customer churn.
5. Credit Score Distribution
<img width="705" height="571" alt="Screenshot 2026-06-04 203027" src="https://github.com/user-attachments/assets/2ab1469e-7b21-416c-bb78-81490d3ba9fa" />

Box plot of customer credit scores.

sns.boxplot(x=data["CreditScore"])

Purpose:

Detect outliers.
Analyze credit score spread.
6. Correlation Heatmap
<img width="797" height="677" alt="Screenshot 2026-06-04 203037" src="https://github.com/user-attachments/assets/046188b1-3c66-4a4c-94c3-9758e6bd06c6" />

corr = data.corr(numeric_only=True)
sns.heatmap(corr, annot=True)

Purpose:

Measure relationships between variables.
Identify features highly related to churn.
Customer Churn Analysis
Gender vs Churn
data.groupby("Gender")["Churn"].value_counts()

Analyzes churn behavior across genders.

Active Member vs Churn
data.groupby("IsActiveMember")["Churn"].value_counts()

Determines whether active customers are less likely to churn.

Products vs Churn
data.groupby("NumOfProducts")["Churn"].value_counts()

Analyzes the effect of product usage on customer retention.

Results Summary

Dataset Size:

100,000 customers

Churn Customers:

25,305

Non-Churn Customers:

74,695

Churn Rate:

Approximately 25.3%

Key Findings:

Inactive customers have a higher chance of churn.
Customers with only one product are more likely to churn.
Low balance and low credit score contribute to churn risk.
Active customers generally show better retention.
Output Files
Generated Dataset
customer_churn_data.csv

Contains all customer records and churn labels.

How to Run
Install Required Libraries
pip install pandas numpy matplotlib seaborn
Execute the Script
python customer_churn_analysis.py

The program will:

Generate the dataset.
Save it as CSV.
Display statistical summaries.
Create visualizations.
Perform churn analysis.
Future Improvements
Apply Machine Learning models:
Logistic Regression
Decision Tree
Random Forest
XGBoost
Improve churn prediction accuracy.
Add real-world customer data.
Build an interactive dashboard using:
Streamlit
Power BI
Tableau
