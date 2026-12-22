Welcome to the Predicting-Diabetes-Outcomes-Using-Machine-Learning- wiki!

Executive Summary: 
 
Aim and Dataset 

This project uses a data from Pima Indian women aged 21 and over to develop a 
machine learning model for predicting diabetes risk. The dataset includes 798 records and 11 variables, covering diagnostic measurements, lifestyle factors, genetic indicators, and a binary target variable. The diagnostic features consist of Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, and Age. The lifestyle and genetic information are 
captured through PhysicalActivityLevel and FamilyHistory. The target variable, 
Outcome, takes the value 1 for a confirmed diabetes diagnosis and 0 otherwise.  

The aim of the project was to work through the full machine learning lifecycle, from exploratory data analysis (EDA) and data preparation to model development and ethical considerations, to gain a deeper understanding of both the technical and societal aspects of predictive modelling in healthcare. 
 
Main EDA Findings 
EDA was conducted to assess data quality, class distribution, and feature 
characteristics. The dataset contained 28 duplicates and a total of 710 missing values across five variables. An outlier analysis using the interquartile range method identified the presence of outliers across several features, with DiabetesPedigreeFunction and Insulin showing the highest proportions. The Outcome variable exhibits class imbalance, with the diabetic minority class constituting 34.81% of observations compared to 65.19% for the non-diabetic majority.
 
Analysis of mean values by outcome showed that diabetic individuals had higher 
values for key features, including glucose, BMI, insulin, age, and number of 
pregnancies, confirming their predictive importance. The correlation matrix revealed strong relationships such as Insulin & Glucose and BMI & SkinThickness, while DiabetesPedigreeFunction showed weak associations. The clustermap highlighted a clear relationship between age and pregnancies, with blood pressure appearing independent. 

 
2 
 
Overview of Data Preparation 

Data preparation systematically addressed quality issues, including the removal of duplicates, imputation of missing values using the mean or mode, and handling of outliers through transformation techniques. Following this, feature engineering created meaningful Age and BMI categories, while all categorical variables were encoded using one-hot encoding to generate dummy features. The class imbalance in the Outcome variable was corrected using an oversampling technique (RandomOverSampler), and all features were scaled using MinMaxScaler. The dataset was then split into 80/20 training and test sets, with cross-validation applied within the training set to ensure robust model evaluation and effective hyperparameter tuning.  
 
Models Used and Key Results 

To identify the most suitable predictive model for diabetes, we implemented and 
rigorously evaluated three machine learning algorithms: Logistic Regression, Support Vector Machine (SVM), and Random Forest. A 5-fold cross-validation approach was used during training to assess generalisation, and final performance was evaluated on a held-out test set. Key metrics, including Test Accuracy, F1-score, Precision, Recall, and ROC AUC, were computed to provide a comprehensive assessment of each model’s predictive power and reliability. 

Random Forest emerged as the best-performing model, achieving the highest test 
accuracy of 87%, F1-score of 0.88, precision of 0.81, recall of 0.96, and ROC AUC of 0.95. These results demonstrate its exceptional ability to correctly identify diabetic patients while maintaining strong overall predictive performance. 

Support Vector Machine (SVM) showed strong performance with a test accuracy of 
84%, F1-score of 0.85, precision of 0.80, recall of 0.91, and ROC AUC of 0.89, 
indicating solid discriminative capability and good identification of diabetic cases. 

Logistic Regression delivered stable but comparatively lower performance, with test accuracy of 83%, F1-score of 0.84, precision of 0.79, recall of 0.89, and ROC AUC 0.88. While it served as a useful baseline, it fell short of SVM and Random Forest in overall predictive capability. 


3 
 
Given its superior test performance across all metrics, exceptional recall for diabetic patients, and robust discriminative ability, Random Forest was selected as the final model for deployment. Its ensemble structure allows it to capture complex feature interactions and provides the most reliable predictions for identifying individuals with diabetes, ensuring an optimal balance between minimising false positives and false negatives in a healthcare context. 
 
 
Ethical Analysis of the Dataset and Model: 
 
The use of machine learning (ML) models in healthcare prediction offers significant potential to improve early diagnosis and resource allocation. However, it also raises critical ethical challenges surrounding bias, fairness, transparency, and accountability. The Pima Indians Diabetes Database, used in this project, provides a clear example of these challenges. Although it is a valuable educational resource, its structure and scope require careful ethical consideration to avoid reinforcing inequalities in predictive healthcare systems. 

The primary ethical concern stems from the demographic composition of the dataset, which contains medical records exclusively from women of Pima Indian heritage aged 21 and older. This limited representation introduces sampling bias, as the resulting model learns patterns specific to this subgroup. Applying the model to other populations, “for instance, men, younger individuals, or people of different ethnic backgrounds”, risks domain shift, leading to inaccurate predictions and potential harm. As noted by Obermeyer and Mullainathan (2019), algorithmic bias in health systems often arises when models are trained on data that fail to reflect population diversity. This highlights the ethical imperative of ensuring inclusivity in dataset design and model validation. 

In predictive healthcare, the consequences of classification errors are not equally weighted. False negatives, cases where diabetic individuals are misclassified as non diabetic, can delay diagnosis and treatment, leading to severe health consequences. Conversely, false positives may cause unnecessary anxiety and testing costs. Ethical 

 
4 
 
ML development therefore requires an explicit balancing of these trade-offs, prioritising the minimisation of false negatives to protect patient welfare. This principle aligns with broader healthcare ethics emphasising beneficence and non-maleficence. 

Fairness interventions such as group-aware thresholds, subgroup calibration, or 
re-sampling techniques can help reduce bias by ensuring that prediction 
performance remains equitable across different demographic segments. These 
approaches reflect the guidance of Barocas and Selbst (2016), who argue that fairness cannot be achieved merely through statistical parity, but must account for social and contextual inequalities embedded in data. This emphasis on actionable fairness aligns with the fairness and accountability pillars of the SAFE-D (Security, Accountability, Fairness, Explainability, Data Quality) framework, which provides a practical lens for 
addressing these core concerns.
 
Beyond fairness, predictive modelling in healthcare demands strong data governance. The dataset used in this project was anonymised and synthetic in nature; however, in real-world contexts, patient data handling must comply with privacy standards such as GDPR and the WHO’s ethical principles for AI in health (WHO, 2021). Proper data anonymisation, consent management, and retention policies are critical to protect individual rights and foster public trust. In addition, transparent documentation, including metadata about data collection and processing decisions, strengthens accountability and reproducibility. These requirements are foundational to the security pillar of the SAFE-D framework and the transparency and accountability principles outlined in the EU Trustworthy AI Guidelines and the UK AI White Paper (2023). 

While this project provides a valuable opportunity to explore the full ML lifecycle, several limitations must be acknowledged. The restricted demographic scope of the Pima Indians Diabetes Database limits the model’s external validity and raises concerns about bias if applied to broader populations. Additionally, the dataset’s small size (approximately 800 samples) and age restrict the model’s capacity to generalise and reflect modern clinical standards. Missing values, mild outliers, and class imbalance further introduce uncertainty into the analysis. Ethically, these limitations reinforce the need for caution in interpreting predictive outcomes, especially when such models might inform medical decisions. 

 
5 
 
Future work should focus on addressing these ethical and technical challenges 
through several key directions. First, the integration of larger and more diverse 
datasets representing multiple ethnicities, genders, and geographical contexts would significantly improve model fairness and generalisation. Collaborating with healthcare institutions and ethics committees can ensure inclusive and transparent data collection align with responsible AI principles, specifically the WHO’s (2021) principle for AI in health that calls for development in the public interest and through multi-stakeholder engagement. 

Second, adopting fairness-aware ML techniques, such as equalised odds or 
demographic parity measures, would enable systematic bias detection and mitigation.Cost-sensitive learning and adaptive thresholding could further reduce the risk of harmful false negatives, aligning model performance with clinical priorities. Finally, incorporating model cards and dataset datasheets, structured documentation tools, would enhance transparency by explicitly communicating data provenance, limitations, and intended use cases. 

In conclusion, while the predictive modelling of diabetes using the Pima dataset 
demonstrates the potential of ML in healthcare, it also exposes fundamental ethical considerations surrounding data bias, fairness, and accountability. A responsible approach must go beyond technical optimisation to embrace ethical reflection, inclusive design, and transparent governance. This approach should be explicitly guided by established frameworks such as EU Trustworthy AI Guidelines, UK AI White Paper (2023), WHO guidance and practical lenses like SAFE-D, ensuring that AI tools contribute equitably and safely to global health improvement. 
 

 
6 
 
References 
 
• Barocas, S., & Selbst, A. D. (2016). Big Data’s Disparate Impact. California Law 
Review, 104(3), 671–732. 
• European Commission. (2019). Ethics guidelines for trustworthy AI. High-Level 
Expert Group on Artificial Intelligence. 
• UK Department for Science, Innovation & Technology. (2023). A pro-innovation 
approach to AI regulation (Policy Paper). 
• Obermeyer, Z., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm 
used to manage the health of populations. Science, 366(6464), 447–453. 
• World Health Organization (WHO). (2021). Ethics and governance of artificial 
intelligence for health: WHO guidance. Geneva: WHO.