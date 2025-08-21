# financeriskprofiling
A financial risk profiling system that categorizes individuals into high, medium, or low-risk groups based on their financial behavior. Using a dataset of 1M+ customer records with 50 features, the project applies preprocessing, rule-based classification, supervised ML, and unsupervised learning to uncover hidden patterns in financial stability.

---

## Objectives
- Identify **key financial risk indicators** (e.g., debt-to-income ratio, credit score).
- Develop **rule-based and ML-based classification** for risk profiling.
- Use **distributed computing (AWS + Spark)** for scalable data processing.
- Explore **unsupervised learning (clustering)** for hidden behavioral patterns.
- Provide **visual dashboards** for insights and decision-making.

---

## Methodology

### Data Preprocessing
- Removed lifestyle features with weak correlation to risk.
- Handled missing values via imputation and "unknown" categories.
- Encoded categorical features & standardized numerical features.
- Engineered new features:
  - Debt-to-Asset ratio  
  - Savings-to-Income ratio  
  - Debt-to-Income ratio  
- Stored data in **Parquet format** for optimized querying.

### Exploratory Analysis (AWS Athena)
- Identified users with **high debt-to-income ratios**.  
- Flagged individuals with **multiple credit inquiries & low credit scores (<580)**.  

### Financial Risk Categorization
- **Rule-based system**:  
  - High Risk: credit score <580, DTI >0.6, defaults history  
  - Medium Risk: credit score 580–700, DTI 0.3–0.6  
  - Low Risk: credit score >700, DTI <0.3  

- **Random Forest Classifier**  
  - Accuracy: **97.3%**  
  - High precision & recall  
  - Feature importance: **debt-to-income ratio + credit score = ~90% weight**

### Clustering (K-Means)
- Segmented customers into **behavioral clusters** based on liabilities, debt ratios, and credit scores.
- Removed one outlier cluster for consistency.

<img width="345" height="183" alt="image" src="https://github.com/user-attachments/assets/94fb6e39-1697-49a7-960f-8a41763a74df" />
<img width="285" height="162" alt="image" src="https://github.com/user-attachments/assets/6990157c-015b-4699-8c3e-cb87ec883d2f" />

---

## Cloud Architecture

The pipeline leverages **AWS services**:

1. **Amazon S3** – raw & processed data storage.  
2. **AWS Lambda** – automated ingestion of new financial data.  
3. **Amazon Athena** – serverless querying of parquet files.  
4. **Amazon MWAA (Airflow)** – orchestrates preprocessing and training.  
5. **Amazon SageMaker** – model training & deployment.  
6. **API Gateway** – enables **real-time risk scoring**.  
7. **Amazon QuickSight** – dashboards & visual insights.
   
<img width="302" height="159" alt="image" src="https://github.com/user-attachments/assets/507c82d7-0fbf-47ca-a6c8-a1fea4142042" />
<img width="323" height="169" alt="image" src="https://github.com/user-attachments/assets/b0047957-b461-4ad1-850b-0b4d6ef543bd" />


---

## Results

- **Random Forest Classifier**:  
  - Accuracy: **97.3%**  
  - Recall/F1-score: consistently high across classes.  

- **Key Insights**:  
  - Debt-to-income ratio & credit score dominate risk classification.  
  - High-risk individuals show **financial stagnation** (low savings, high credit dependency).  
  - Low-risk individuals display **investment-oriented saving patterns**.  

---

## Challenges & Solutions
- **Imbalanced data** → handled with stratified sampling + SMOTE.  
- **Missing values** → imputation strategies to reduce bias.  
- **Large dataset (1M+)** → distributed processing with Spark & AWS Athena.  

---

## Future Work
- Improve **model interpretability** using SHAP/LIME.  
- Expand into **real-time credit risk scoring** APIs.  
- Integrate alternative data sources (e.g., **transaction-level behavioral data**).  

---

## Reference
Mukherjee, D. (n.d.). *Financial risk data (large)* [Dataset]. Kaggle.  
Retrieved March 13, 2025, from [https://www.kaggle.com/datasets/deboleenamukherjee/financial-risk-data-large](https://www.kaggle.com/datasets/deboleenamukherjee/financial-risk-data-large)

---
