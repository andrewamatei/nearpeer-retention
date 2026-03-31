# nearpeer-retention
Analyzed merged university and Nearpeer engagement data to identify the behavioral and demographic factors linked to student retention and census enrollment, using exploratory data analysis and logistic regression to support targeted intervention strategies.

# Enhancing Student Retention and Engagement Through Peer-to-Peer Networking Platforms

## Overview

This project analyzes how student engagement on the Nearpeer platform relates to census enrollment and student retention. The goal is to identify the social, behavioral, and demographic factors that influence whether students remain engaged and enrolled.

The analysis combines university data with platform engagement data from Nearpeer to understand how peer-to-peer interaction, orientation participation, commitment level, and early activity patterns affect student outcomes.

## Business Problem

Higher education institutions continue to face challenges with student retention, engagement, and belonging, especially in digital and hybrid learning environments. Traditional analytics often miss the non-academic factors that shape student success, such as peer connection, social participation, and early engagement behavior.

Nearpeer aims to address this gap by helping institutions understand which student behaviors are linked to stronger enrollment outcomes and where targeted interventions can improve retention.

## Objective

The project focuses on two main questions:

1. Are students who are committed to Nearpeer but show low engagement less likely to remain enrolled at census?
2. Do students who engage with Nearpeer early have higher enrollment rates at census?

## Data Sources

The analysis uses two linked datasets merged by `User ID`:

- **University Data**
  - Academic and demographic information
  - Enrollment and commitment status
  - Orientation participation
  - Approximately 21,687 rows and 16 columns

- **Nearpeer Data**
  - Platform engagement and interaction data
  - Group participation, chats, number of peers, friends, sessions, and interests
  - Approximately 1,727 rows and 49 columns

- **Merged Dataset**
  - Combined university and Nearpeer data
  - 1,056 rows and 64 columns

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression

## Data Preparation

The data preparation process included:

- merging university and Nearpeer datasets using `User ID`
- handling missing values in categorical and numerical features
- cleaning text and date fields
- converting date fields into datetime format
- encoding binary categorical variables into numeric form
- preparing features for modeling and analysis

## Exploratory Data Analysis

The exploratory data analysis highlighted several patterns:

- Enrolled students showed much higher engagement across key platform metrics
- Orientation attendance and commitment rates were substantially higher among enrolled students
- Strong social indicators such as number of peers and total friends were positively associated with engagement
- Active days were highly right-skewed, with a small group of very active users and many low-activity users
- Younger users, especially those in the 20 to 25 age range, tended to show stronger social activity on the platform
- Prolonged inactivity appeared to be associated with lower enrollment likelihood

## Modeling Approach

The project used logistic regression to evaluate the relationship between engagement behavior and enrollment status.

### Hypothesis 1
Students who are committed to Nearpeer but show low engagement are less likely to be enrolled at census.

### Hypothesis 2
Students who engage with Nearpeer early are more likely to be enrolled at census.

### Model Process

- selected relevant engagement and demographic features
- split the data into training and testing sets using an 80/20 split
- trained logistic regression models
- evaluated performance using accuracy, precision, recall, confusion matrix, and classification reports

## Key Findings

### Hypothesis 1 Findings

- The model achieved about **95% accuracy**
- Commitment level was a very strong predictor of enrollment
- Living on campus was also positively associated with enrollment
- Some engagement features such as sessions and chats were not statistically significant in the final model
- The model showed issues with multicollinearity and convergence, especially around the commitment variable

### Hypothesis 2 Findings

- The model also achieved about **95% overall accuracy**
- A longer gap between profile completion and last activity was negatively associated with enrollment
- Early and consistent engagement appeared to support stronger enrollment outcomes
- Class imbalance reduced the model’s ability to correctly predict the enrolled class

## Recommendations

Based on the analysis, the following actions were recommended:

- target residential students with tailored engagement strategies
- strengthen support for committed users to increase conversion to enrollment
- improve early engagement through orientation and onboarding experiences
- re-engage low-activity and non-enrolled students with personalized outreach
- continue monitoring behavior trends through regular data analysis
- explore artificial intelligence and machine learning methods for more personalized platform experiences
- optimize the platform for mobile users and younger student populations

## Project Value

This project demonstrates how analytics can support student success by connecting social engagement data with institutional enrollment outcomes. It shows the value of combining behavioral data, demographic factors, and predictive modeling to guide retention strategy.

The work is relevant to:

- student retention analytics
- education technology
- product analytics
- user engagement analysis
- predictive modeling in higher education

## Repository Contents

- `Nearpeer_project.docx` – full project report
- `notebooks/` – analysis notebooks
- `data/` – cleaned or sample datasets, if included
- `images/` – charts and visualizations for the project

## Author

Andrew Amartei
