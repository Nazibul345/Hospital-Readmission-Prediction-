

	
Hospital Readmission Prediction 
Project title:	
Hospital Readmission Prediction Using Machine Learning
Submitted by: Nazibul Islam 
Roll No: 242025022
Program: AI / Machine Learning / AI in Healthcare
Organization: Denvey EduGrow
Submission Date:10 January 2026









Declaration
I hereby declare that the project entitled “Hospital Readmission Prediction Using Machine Learning” is an original work carried out by me under the guidance and supervision of the academic mentors at Denvey EduGrow. This project has not been submitted previously, in whole or in part, to any other university or institution for the award of any degree, diploma, or certification.

All sources of information used in this project have been duly acknowledged. Any resemblance to existing work is purely coincidental.


Student Signature: Nazibul Islam 
Date: 10-01-2026








Acknowledgement
I would like to express my sincere gratitude to Denvey EduGrow for providing the opportunity to work on this practical and healthcare-focused machine learning project. I am deeply thankful to my mentors and instructors for their continuous guidance, valuable feedback, and technical support throughout the project.
I also extend my appreciation to the open-source community and developers of Python libraries such as Pandas and Scikit-learn, which made the implementation of this model possible. Finally, I thank my peers and family members for their encouragement during the completion of this project.
	












Abstract
Hospital readmissions pose a significant challenge to healthcare systems worldwide, leading to increased costs, inefficient resource utilization, and reduced quality of patient care. Early identification of patients at high risk of readmission can help hospitals improve discharge planning, optimize treatment strategies, and reduce avoidable readmissions.
This project presents a machine learning–based hospital readmission prediction system using Logistic Regression. The model is trained on patient-related attributes such as age, number of medical procedures, number of medications, and time spent in the hospital. Data preprocessing, feature scaling, model training, and performance evaluation were performed using Python and the Scikit-learn library.
The experimental results demonstrate that machine learning techniques can effectively classify patients into readmission and non-readmission categories. This system can serve as a clinical decision-support tool to assist healthcare professionals in identifying high-risk patients and improving overall hospital management.









Introduction
Modern healthcare institutions generate large volumes of patient data related to diagnosis, treatment, medications, and hospital stays. One of the major operational challenges faced by hospitals is patient readmission, where patients return shortly after discharge. High readmission rates often indicate suboptimal treatment, poor discharge planning, or insufficient follow-up care.
Traditional methods for predicting readmissions rely heavily on manual assessment and basic statistical rules, which may not effectively capture complex relationships among multiple patient attributes. With the growing availability of healthcare data, machine learning (ML) provides powerful tools for discovering patterns and making predictive decisions.
This project applies Logistic Regression, a widely used classification algorithm, to predict whether a patient is likely to be readmitted based on clinical and demographic features. The goal is to develop a simple, interpretable, and scalable AI-driven system for hospital readmission risk assessment.










Problem Statement
Hospital readmissions increase healthcare costs and burden medical infrastructure. Manual identification of high-risk patients is time-consuming and prone to human error.
There is a critical need for an automated and data-driven system that can:
•	Analyze patient attributes effectively
•	Predict the likelihood of hospital readmission
•	Support clinicians in making informed discharge and follow-up decisions











Objectives
The primary objectives of this project are:
•	To analyze patient-related healthcare data for readmission patterns
•	To implement a machine learning classification model using Logistic Regression
•	To evaluate the model using standard performance metrics
•	To develop a framework that can be extended to real-world hospital datasets














Dataset Description
The dataset used in this project consists of patient-related features relevant to hospital readmission.
Attributes:
•	Age: Age of the patient
•	Number of Procedures: Total medical procedures performed
•	Number of Medications: Number of prescribed medications
•	Time in Hospital: Duration of hospital stay (in days)
•	Readmitted (Target Variable):
o	1 → Patient was readmitted
o	0 → Patient was not readmitted
The dataset was structured into a Pandas DataFrame for preprocessing and model training.











Methodology
1. Data Collection
A structured dataset was created representing hospital patient information, including medical history and hospital stay attributes.
2. Data Preprocessing
•	Data was converted into a Pandas DataFrame
•	Features (X) and target variable (y) were separated
•	The dataset was split into training and testing sets using train-test split
•	Feature scaling was applied using StandardScaler to normalize the data
3. Feature Selection
The following features were used:
•	Age
•	Number of procedures
•	Number of medications
•	Time in hospital
These features were selected due to their relevance in determining patient health complexity and likelihood of readmission.
4. Model Implementation
•	Algorithm Used: Logistic Regression
•	The model was trained using scaled training data
•	Predictions were generated on test data
5. Performance Evaluation	
The model was evaluated using:
•	Accuracy Score
•	Confusion Matrix	
Tools & Technologies Used
 Programming Language: Python
Libraries:
•	Pandas – Data handling
•	NumPy – Numerical operations 
•	Scikit-learn – Model training, preprocessing, and evaluation
Development Environment: VS Code
	











Machine Learning Model Used
Logistic Regression
Logistic Regression is a supervised machine learning algorithm used for binary classification problems. It estimates the probability that a given input belongs to a particular class.
Why Logistic Regression
•	Simple and interpretable
•	Works well with small and structured datasets
•	Efficient for binary outcomes such as readmitted vs. not readmitted
•	Provides probability-based outputs useful in healthcare decision-making













Performance Evaluation
The model’s performance was assessed using:
•	Accuracy Score: Measures the overall correctness of predictions
•	Confusion Matrix: Shows true positives, true negatives, false positives, and false negatives
•	Classification Report: Provides precision, recall, and F1-score for both classes
These metrics help determine how well the model distinguishes between patients who are likely to be readmitted and those who are not.








Results and Discussion
The Logistic Regression model successfully classified patient readmission outcomes based on the provided healthcare attributes. Feature scaling improved convergence and model performance.
The confusion matrix revealed how accurately the system identified high-risk patients, while the classification report demonstrated balanced precision and recall for both readmission and non-readmission cases.
Although the dataset used was relatively small, the results confirm that machine learning can effectively support hospital decision-making processes. With larger real-world datasets, this approach can significantly enhance predictive accuracy and clinical usefulness.









Conclusion
This project demonstrates the effective use of machine learning for hospital readmission prediction. By leveraging Logistic Regression and essential patient features, the system can identify individuals at higher risk of returning to the hospital.
The model is simple, interpretable, and scalable, making it suitable for integration into healthcare analytics systems. Such AI-driven solutions can help reduce healthcare costs, improve patient outcomes, and support clinicians in data-informed decision-making.















Future Scope
•	Integration with real hospital electronic health records (EHR)
•	Use of advanced algorithms such as Random Forest, XGBoost, or Neural Networks
•	Inclusion of additional features like diagnosis codes, lab results, and patient history
•	Deployment as a hospital dashboard or web-based application
•	Real-time prediction for discharge planning and follow-up scheduling

















References
•	Scikit-learn Documentation – Machine Learning in Python
•	Pandas Official Documentation
•	Research Literature on Machine Learning in Healthcare Analytics
•	Studies on Hospital Readmission Prediction Models



