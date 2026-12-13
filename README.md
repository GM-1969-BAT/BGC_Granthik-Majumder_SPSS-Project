# Student Placement Probability Prediction using IBM SPSS MODELER
# 1. Overview
Student Placement Probability Prediction is a predictive analytics project that uses student academic records, technical skills, communication abilities, internships, certifications, and other relevant factors to estimate the probability of a student getting placed in a company.
The project uses historical student data to identify patterns and relationships between different factors that influence campus placements. By applying machine learning techniques through IBM SPSS Modeler, the system can analyse student profiles and predict their placement chances.
This project helps students understand their strengths and weaknesses while allowing educational institutions to identify students who may need additional training and career guidance.
# 2. Problem Statement
Getting placed in a reputed company is one of the major goals of students after completing their education. However, not every student gets equal placement opportunities. Factors such as academic performance, technical knowledge, communication skills, internships, certifications, and interview performance can influence placement outcomes.
Many educational institutions face difficulties in identifying students who are more likely to get placed and those who require additional support. Without proper data analysis, it becomes challenging to understand the major factors affecting student placements.
Therefore, this project aims to develop a predictive model using IBM SPSS Modeler that analyses student-related data and estimates their probability of getting placed. The model will help identify important placement factors and provide useful insights to students and institutions for improving placement preparation and employment opportunities.
# 3. Objectives

The main objectives of this project are:

1. Predict Placement Probability - Estimate the chances of students getting placed based on their academic and personal performance-related data.

2. Identify Important Factors - Determine which factors, such as CGPA, communication skills, internships, and technical skills, influence placement outcomes.

3. Analyze Student Performance - Examine students' academic records and skill levels to understand their placement readiness.

4. Identify At-Risk Students - Identify students who have a lower probability of getting placed and may require additional guidance.

5. Improve Placement Preparation - Help students understand which skills and areas they need to improve to increase their placement chances.

6. Support College Placement Cells - Provide useful insights to colleges for planning training programmes, workshops, and placement activities.

7. Apply Predictive Analytics - Use IBM SPSS Modeler and machine learning techniques to develop and evaluate a predictive model.

8. Generate Data-Driven Insights - Discover hidden patterns and relationships between student characteristics and placement results.

# Dataset
Source: https://www.kaggle.com/datasets/mobeenfatimah/student-career-success-prediction-dataset

Key Attributes :
- Demographics & Academics - Student, Age, Gender, University Year, Major, Attendance Percentage, Study_Hours_Per_Week, CGPA, and Academic Performance.
-	Technical & Practical Experience - Programming Skill, Projects Completed, Certifications, Hackathons, Internships, and GitHub Profile. 
-	Soft Skills & Profile Readiness - Leadership Experience, LinkedIn Profile, Resume Score, Communication Skills, Teamwork, Problem-solving and English Proficiency.
-	Evaluation Scores - Interview Score and Employability Score.
-	Placement & Compensation Outcomes - Placement Status, Company Tier, Career Field, Placement Mode, and Starting_Salary_USD.

  # Tools and Technologies 
- IBM SPSS Modeler – for Data Modeling and Visualization
- CHAID Algorithm – for Decision Tree-based Classification
- MS Excel / CSV – for Data Preprocessing
# Methodology 
- Data Import - Loaded dataset into IBM SPSS Modeler and verified column integrity.
- Data Preparation - Cleaned and standardized data, handled missing values.
- Variable Assignment - Defined Placement Status as the target variable and assigned predictor roles.
- Model Configuration - Set CHAID parameters including significance level and maximum tree depth.
- Model Execution - Trained the CHAID model and generated decision tree outputs.
- Result Interpretation - Analyzed node splits and extracted Placement Status-related business rules.
# Conclusion 
The CHAID decision tree effectively identifies students with higher Placement Status and Rate. By applying this model, colleges an actively start employability training early, align courses with real industry needs, and build active partnerships with recruiters and alumni.

<img width="1917" height="1140" alt="Screenshot 2026-12-13 154607" src="https://github.com/user-attachments/assets/5b2e26ab-55e2-4239-8d9b-cca5dc1d5102" />

## Author 
**Granthik Majumder**

*Bhawanipur Global Campus*

*Supervisor: Mr. Robin Tyagi* 
