# ITEC 5040 – Data Analytics Project: Predicting Prescription Abandonment

**Author:** Shruti Malik, MBBS, MHSA
**Instructor:** Dr. C

## Overview

This repository contains the course project for ITEC 5040, focused on predicting **prescription abandonment** using machine learning classification techniques. The project is inspired by real-world observations as a pharmacy technician at CVS, where unclaimed prescriptions — returned to stock (RTS) — represent both a lost revenue opportunity and a critical gap in patient care.

## Business Question

> Can we predict, based on a patient's initial encounter data, which patients are at high risk of not picking up their prescription?

## Dataset

- **Source:** [UCI Machine Learning Repository – Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)
- **Records:** 100,000+ de-identified inpatient encounters across 130 U.S. hospitals
- **Target Variable:** Readmission status (used as a proxy for medication non-adherence/abandonment)
- **Key Features:** Age, race, gender, number of medications, primary diagnosis (ICD-9), change in diabetic medications, prior inpatient visits

## Tools & Technologies

- **Language:** Python 3
- **Libraries:** pandas, scikit-learn, matplotlib, seaborn
- **Models:** Logistic Regression (baseline), Random Forest, Gradient Boosting

## Project Structure

```
5040-Assignment-1/
│
├── Week1_Project_Proposal.docx   # Week 1 – Individual Project Topic Proposal (Word)
├── Week1_Project_Proposal.pdf    # Week 1 – Individual Project Topic Proposal (PDF)
└── README.md
```

## Confidentiality

This project uses only publicly available, fully de-identified data. No proprietary, workplace, or personally identifiable information (PII) is used at any stage.
