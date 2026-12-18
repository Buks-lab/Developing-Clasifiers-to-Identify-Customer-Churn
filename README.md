DEVELOPING CLASSIFIERS TO IDENTIFY CUSTOMER CHURN IN BROADBAND SERVICE DELIVERY
A Machine Learning Approach to Predicting Customer Churn and Identifying High-Risk Broadband Customers
📌 Project Overview

Customer churn is a significant challenge in the broadband telecommunications industry, as losing subscribers affects revenue, profitability and long-term business growth. With increasing competition among internet service providers, understanding why customers discontinue their subscriptions and identifying those likely to leave are essential for effective customer retention.

This project focuses on developing machine learning classifiers to predict customer churn in broadband service delivery. Using Python, data analytics and supervised machine learning techniques, the project investigates customer behaviour, service interactions, subscription patterns and other relevant factors associated with customer churn.

The analysis explores customer tenure, support contacts, contract characteristics and other customer-related variables to identify patterns that distinguish customers who remain with a broadband provider from those who discontinue their services.

In addition, the project develops a customer risk segmentation approach to identify subscribers who may be at greater risk of leaving, enabling broadband providers to implement proactive and targeted customer retention strategies.

🎯 Project Objectives

The primary objectives of this project are to:

Investigate the factors influencing customer churn in broadband service delivery.
Explore customer demographics, service usage and behavioural patterns associated with churn.
Analyse the relationship between customer tenure, support interactions and churn behaviour.
Develop and evaluate machine learning classifiers for predicting customer churn.
Identify customers at risk of churning within a one-year period.
Develop customer risk segments using relevant behavioural indicators.
Evaluate model performance using appropriate classification metrics.
Provide data-driven recommendations to improve customer retention and service delivery.
📂 Dataset Information

Dataset Name: tele_data.csv

The dataset contains customer-related information used to investigate churn behaviour and develop predictive models.

Key variables explored include:

Feature	Description
Customer_Tenure_months	Number of months a customer has subscribed to the broadband service.
Contacts_in_last_7_days	Number of times a customer contacted customer support within the last seven days.
Churn_within_1yr	Indicates whether a customer churned within one year (Yes/No).
Churn	Indicates whether a customer has discontinued the service.
Contract Type	Type of subscription agreement held by the customer.
Monthly Charges	Monthly amount paid by the customer for broadband services.

Note: The variables listed above represent key features explored in the project. The complete dataset may contain additional variables used during analysis and model development.

🛠️ Technologies and Tools Used
Python: Data analysis, preprocessing and machine learning implementation.
Pandas: Data cleaning, manipulation and exploratory data analysis.
NumPy: Numerical computations and data processing.
Matplotlib: Data visualisation and graphical analysis.
Seaborn: Statistical visualisation and exploration of relationships between variables.
Scikit-learn: Machine learning model development, training and evaluation.
Jupyter Notebook: Interactive analysis, experimentation and implementation.
GitHub: Project documentation, version control and collaboration.
📊 Project Methodology

The project follows a structured machine learning workflow.

1. Data Understanding and Exploration

The initial stage involves examining the broadband customer dataset to understand its structure, identify relevant variables and investigate the distribution of customer churn.

Exploratory Data Analysis (EDA) is used to investigate:

Customer tenure and subscription patterns.
Frequency of customer support interactions.
Customer churn distribution.
Relationships between customer characteristics and churn.
Potential patterns associated with early customer departure.
2. Data Preprocessing

Data preprocessing prepares the dataset for machine learning.

Activities include:

Checking and handling missing values.
Identifying duplicate records.
Examining data types and inconsistent values.
Encoding categorical variables.
Preparing the target variable for classification.
Selecting relevant predictive features.
Splitting the dataset into training and testing subsets.
3. Customer Churn Analysis

The project investigates customer churn patterns, with particular attention to customers who discontinue broadband services within their first year.

The Churn_within_1yr variable is used to distinguish between:

Yes (1): Customer churned within one year.
No (0): Customer did not churn within one year.

This provides a basis for investigating early customer churn and identifying customer groups that may require additional retention support.

4. Customer Risk Segmentation

A rule-based customer risk segmentation approach is developed using two important behavioural indicators:

Customer tenure.
Number of customer support contacts within the last seven days.

Customers are grouped into three risk categories:

Risk Segment	Conditions	Churn Risk
🔴 High Risk	Tenure ≤ 12 months AND support contacts ≥ 5	Highest
🟠 Medium Risk	Only one of the high-risk conditions is met	Medium
🟢 Low Risk	Tenure > 12 months AND support contacts < 5	Lowest

Key Insight: Customers with relatively short tenure and frequent support interactions may require priority attention, as these characteristics can indicate potential dissatisfaction or unresolved service issues.

Note: These are rule-based risk categories, not machine learning predictions. Their relationship with actual churn is examined through the analysis.

5. Machine Learning Classifier Development

Supervised machine learning classification techniques are used to identify customers who are more likely to churn.

Potential classification algorithms include:

Logistic Regression.
Decision Tree Classifier.
Random Forest Classifier.

The models are trained using historical customer data to identify patterns associated with churn.

The objective is to determine which classification approach provides the most reliable predictions and can support customer retention activities.

6. Model Evaluation

The classification models are evaluated using appropriate performance metrics, including:

Evaluation Metric	Purpose
Accuracy	Measures the proportion of correctly classified customers.
Precision	Measures how many customers predicted to churn actually churned.
Recall	Measures how many actual churn cases were correctly identified.
F1-Score	Balances precision and recall.
Confusion Matrix	Shows correct and incorrect classification outcomes.

Particular attention is given to recall, as failing to identify customers who are likely to churn can result in missed opportunities for customer retention.

📈 Key Areas of Investigation and Insights
1. Customer Tenure and Churn

Customer tenure is investigated to understand whether customers who have recently subscribed to broadband services demonstrate different churn patterns compared with longer-term subscribers.

The analysis explores tenure groups, particularly during the first 12 months of service.

Business Implication: Broadband providers should prioritise customer onboarding, service quality monitoring and engagement during the early stages of the customer relationship.

2. Customer Support Interactions

The frequency of customer support contacts is examined to investigate whether repeated interactions are associated with increased churn.

Frequent support contacts may indicate recurring technical problems, service interruptions or unresolved customer complaints.

Business Implication: Improving technical support, reducing resolution times and proactively addressing recurring service issues may improve customer satisfaction and retention.

3. Early Customer Churn

The project investigates customers who discontinue their broadband subscriptions within one year.

Understanding early churn can help identify weaknesses in onboarding, service delivery and customer experience.

Business Implication: Early identification of dissatisfied customers can help broadband providers intervene before customers decide to leave.

4. Customer Risk Segmentation

The risk segmentation approach provides an additional method of identifying customers who may require retention intervention.

By combining tenure and support interaction frequency, the business can prioritise customers based on observable risk indicators.

Business Implication: Customer retention teams can use risk categories to prioritise engagement, investigate service issues and provide targeted retention support.

💡 Business Recommendations

Based on the areas investigated, the following strategies are proposed:

1. Improve New Customer Onboarding

Provide structured onboarding support for new broadband subscribers.
Monitor customer experience during the first year.
Conduct follow-up engagement to identify early dissatisfaction.
Address installation and connectivity issues promptly.

2. Improve Broadband Service Quality

Monitor recurring technical complaints.
Improve network reliability and service availability.
Reduce the time required to resolve customer issues.
Use support interaction patterns to identify customers experiencing persistent problems.

3. Implement Proactive Customer Retention

Use machine learning predictions to identify customers at risk of churning.
Prioritise high-risk customers for retention interventions.
Develop personalised customer engagement strategies.
Monitor the effectiveness of retention campaigns.

4. Apply Data-Driven Decision-Making

Regularly evaluate customer churn patterns.
Monitor classification model performance.
Update predictive models as customer behaviour changes.
Use predictive insights to support customer retention planning.
📊 Expected Project Outcomes

The project aims to demonstrate how machine learning can support customer churn prediction and improve decision-making in broadband service delivery.

Key outcomes include:

Identification of customer characteristics associated with churn.
Exploration of customer tenure and support interaction patterns.
Analysis of customers who churn within one year.
Development of customer risk segmentation categories.
Implementation of supervised machine learning classifiers.
Comparison of classification model performance.
Identification of customers who may require proactive retention intervention.
Data-driven recommendations for improving broadband customer retention.
📁 Project Structure
text
DEVELOPING-CLASSIFIERS-TO-IDENTIFY-CUSTOMER-CHURN/
│
├── CRep (1).ipynb             # Exploratory data analysis and visualisations
├── Telco_X_Simulation.zip     # Broadband customer dataset
└── README.md                  # Project documentation


The repository structure can be updated as additional notebooks, model files and evaluation reports are developed.


🚀 How to Run This Project
Step 1: Clone the repository
bash
git clone https://github.com/Buks-lab/DEVELOPING-CLASSIFIERS-TO-IDENTIFY-CUSTOMER-CHURN-IN-BROADBAND-SERVICE-DELIVERY-


Step 2: Navigate to the project directory
bash
cd DEVELOPING-CLASSIFIERS-TO-IDENTIFY-CUSTOMER-CHURN


Step 3: Install the required libraries
bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter


Step 4: Launch Jupyter Notebook
bash
jupyter notebook


Step 5: Open the project notebook

Open churn-analysis.ipynb and execute the notebook cells sequentially to explore the dataset, visualisations, customer risk segmentation and machine learning analysis.


🔮 Future Improvements


Potential extensions to this project include:

Exploring additional machine learning algorithms such as Gradient Boosting and XGBoost.
Applying hyperparameter tuning to improve model performance.
Addressing class imbalance using appropriate sampling techniques.
Applying feature selection to identify the most influential churn predictors.
Using cross-validation to assess model generalisation.
Developing an interactive customer churn prediction dashboard using Power BI or Streamlit.
Incorporating customer satisfaction and network performance indicators.
Developing a customer retention recommendation system.
Monitoring model performance over time to identify changes in customer behaviour.


📝 Conclusion

The Developing Classifiers to Identify Customer Churn in Broadband Service Delivery project explores how machine learning and data analytics can be applied to understand and predict customer churn within the broadband telecommunications industry.

By investigating customer tenure, support interactions and other relevant customer characteristics, the project seeks to identify patterns associated with customer departure and develop predictive classification models capable of identifying potential churn cases.

The integration of exploratory data analysis, customer risk segmentation and supervised machine learning provides a structured approach to understanding customer behaviour and supporting proactive retention strategies.

Ultimately, the project demonstrates the potential of predictive analytics to help broadband service providers identify customers at risk of leaving, improve service delivery, strengthen customer relationships and support data-driven business decisions.

The overarching goal is to move from reactive churn management towards proactive, data-driven customer retention.





Author
Bukunmi

Data Scientist | Python | Data Analytics | Data Visualization | Machine Learning | Supervised Learning

GitHub: https://github.com/Buks-lab

Project Repository: https://github.com/Buks-lab?tab=repositories

LinkedIn: https://www.linkedin.com/in/oluwabukunmi-omotosho-586662167

Follow for more Data Science and Machine Learning project 

Thanks for visiting my project!
