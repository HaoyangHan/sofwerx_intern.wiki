Welcome to the sofwerx_intern wiki!

This wiki page is one of the two parts of the GAD project. The other part of this project is available at [this repo](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview).

## Table of Contents

* [Overview](https://github.com/pluviosilla/Anomaly-Detection/wiki#overview)
* [Models](https://github.com/pluviosilla/Anomaly-Detection/wiki/Models) 
* [Future Work](https://github.com/pluviosilla/Anomaly-Detection/wiki/Future-Work)

## Overview

### GAD Purpose

Develop tools and methodologies that can detect EMI (jamming/spoofing) on GPS/GNSS frequencies captured by sensors available with Pixel 2 phones using emerging Open Geospatial Consortium standards that are of interest to USSOCOM stakeholders. 

This repo will mainly discuss the second approach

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

Initially, we were trying to understand what kind of ML problem this project is, and luckily we found out some label(whether specific rows are attacked or not). So this problem was transformed into a binary classification problem. Here we developed a machine learning pipeline for label prediction and classification.

2. discovering feature with a relational database: ETL process

The database we used in this project is based on a relational database in PostgreSQL. The schema of this database could be shown in [this link](https://github.com/sofwerx/TORGI/blob/master/docs/TORGI-GPKG-ERD.png).


3. 