Welcome to the sofwerx_intern wiki!

This wiki page is one of the two parts of the GAD project. The other part of this project is available at [this repo](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview).

## Table of Contents

* Project Overview in a classification problem perspective.
* Models used for classification.
* Difficulties and future improvements.

## Overview

### GAD Purpose

Develop tools and methodologies that can detect EMI (jamming/spoofing) on GPS/GNSS frequencies captured by sensors available with Pixel 2 phones using emerging Open Geospatial Consortium standards that are of interest to USSOCOM stakeholders. 

This repo will mainly discuss the second approach.

### Methodology

* 2 different approaches were developed for this project. The first one using an LSTM model treating AGC & CN0 Signals, with Cross-Correlation Matrices as input. The second approach using 3 day's hand-labeled data and treat the problem as a binary classification problem. See model session for details.  
* Develop pipeline for data extraction(ETL). Determine patterns that indicate jamming by means of exploratory data analysis (EDA). Mining effective feature that has real word value by importance test.
* Understand each parameter in the dataset thoroughly and how it relates to the other parameters.
* Prepare data properly, serializing data from diverse sources, identifying outliers and addressing the problem of imbalanced labels.
* Examine the “gray areas”, i.e. subsets that show jamming activity (Attack = True) but which don’t coincide with a typical jamming profile (for example, low AGC inputs and high CN0 inputs).

#### 1st Approach: Special Attention to AGC & CN0 Signals

See [this repo](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview).

#### 1st Approach: Challenges in Using AGC & CN0 as a Metric

See [this repo](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview).

#### 2nd Approach: Designing Standard Machine Learning Pipeline for Classification

1. Distinguish the problem.

Initially, we were trying to understand what kind of ML problem this project is, and luckily we found out several days' labels(whether specific rows are attacked or not). Certainly, this may cause overfitting problem. But this problem was transformed into a binary classification problem which could be solved by developing ML algorithm. Here we developed a pipeline for label prediction/classification.

2. discovering feature with a relational database: ETL process

The database we used in this project is based on a relational database in PostgreSQL. The schema of this database could be shown in [this link](https://github.com/sofwerx/TORGI/blob/master/docs/TORGI-GPKG-ERD.png). Initially, we used GPS_OBSERVATION_POINTS table, but later we focused on combining multiple tables for finding more features.


3. Data pre-processing.

Here we used multiple methods to improve the quality of dataset:

* Statistical transformation and transfer numerical feature to discrete feature.
* Delete extremely imbalanced and irrelevant feature.
* Standardization.
* Deal with None Value.
* Transfer 13 digit Unix time to real-world time.
* Check for Duplicates.
* Find correlation between target variable and feature.


4. Model Selection and Perfermance Evaluation

During this project, linear-based models and tree-based models were selected out for prediction. After comparing the performance of logistic regression and distributed random forest, finally, a distributed RF was selected because of its better performance. 

Since the dataset is an imbalanced dataset, Precision and Recall are not comprehensive enough for evaluation. Here we used F1, AUC, and Confusion Matrix for evaluation.


5. Difficulties and future improvements.

Several things that should be added to the project are listed below:

* Since the volume of dataset would be extremely big after n to n inner join, we should use sufficient infrastructure such as spark to handling the problem.

* Connect CCM and LSTM model to classifier since CCM could bring lots of extra meaningful features.

* Since the dataset is extremely small and our algorithms are overfitted to it, we should find some method such as semi-supervised learning to overcome this problem.

6. Codes are available in this repo.
