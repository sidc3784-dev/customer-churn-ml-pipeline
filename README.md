# UrbanGo Customer Churn: Data Preprocessing & ML Pipeline

## Project Overview

This project focuses on preparing noisy customer and operational data from UrbanGo, a fictional urban ride-hailing platform, for a customer churn prediction system.

The project is based on an academic assignment from the course **Preprocessing for AI-Ready Data** in the M.Tech Data Science and Engineering programme at BITS Pilani.

The primary objective is to transform raw operational data into a cleaner, more reliable dataset suitable for downstream machine learning.

## Business Problem

UrbanGo wants to identify customers who may stop using its ride-hailing services.

The prediction task is a binary classification problem:

- **1:** Customer churn
- **0:** Customer retained

Before developing predictive models, the dataset requires preprocessing to address missing values, inconsistencies, invalid records and extreme outliers.

## Dataset

The assignment uses a student-specific dataset containing 13 columns.

Example attributes include:

- Customer age
- Trip distance
- Fare amount
- Lifetime rides
- Customer rating
- Payment type
- City
- Customer churn indicator

The raw data contains several quality issues that must be addressed before machine learning.

The original student-specific dataset is not included in this public repository.

## Project Objectives

### 1. Data Quality Assessment

- Measure missing-value percentages.
- Identify invalid customer ages.
- Detect duplicate records.
- Identify inconsistent categorical values.
- Generate schema metadata.
- Examine skewness and kurtosis.

### 2. Missing Data Treatment

- Preserve missingness information where appropriate.
- Apply median imputation to skewed numerical attributes.
- Explore KNN-based imputation using scaled numerical features.
- Compare variance before and after mean imputation.

### 3. Data Cleaning and Transformation

- Remove logically impossible records.
- Apply IQR-based outlier capping.
- Transform highly skewed numerical attributes.
- Analyze contextual differences across cities.

### 4. Machine Learning Evaluation

Evaluate how preprocessing affects downstream binary classification using Logistic Regression.

The intended comparison is between model performance on raw and preprocessed datasets.

## Technologies

- Python
- Pandas
- Scikit-learn
- YData Profiling
- Jupyter Notebook

## Academic Context

**Institution:** BITS Pilani  
**Programme:** M.Tech in Data Science and Engineering (WILP)  
**Course:** DSE ZG505 – Preprocessing for AI-Ready Data  
**Project Type:** Academic Assignment

## Implementation Status

This repository is being organized to document the project.

Source code, preprocessing outputs and verified evaluation results will be added separately where publication is permitted.

## Notes

- This README is an original summary of the academic problem.
- The instructor-provided assignment document is not redistributed.
- No model accuracy figures are claimed until verified from actual execution results.
- Academic collaboration and individual contributions will be acknowledged accurately.
