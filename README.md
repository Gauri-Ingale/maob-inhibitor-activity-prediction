# Development of Machine Learning Regression Models for Predicting pIC50 of MAO-B Inhibitors

## Overview
This project develops machine learning regression models to predict the inhibitory activity (pIC50) of Monoamine Oxidase-B (MAO-B) inhibitors. Molecular descriptors were generated using RDKit and Mordred, followed by feature selection, model training, and molecular docking validation.

## Dataset
- ChEMBL MAO-B inhibitors (4538 compounds)
- DrugBank compounds (9137 compounds)

## Workflow
1. Dataset collection
2. Descriptor generation using RDKit and Mordred
3. Data preprocessing
4. Feature selection
5. Model training
6. DrugBank screening
7. Molecular docking validation

## Machine Learning Models
- Random Forest Regressor
- XGBoost Regressor
- Stacked Ensemble Model

## Results

| Model | R² Score | MAE | RMSE |
|---------|---------|---------|---------|
| Random Forest | 0.5853 | 0.6121 | 0.8144 |
| XGBoost | 0.6441 | 0.5516 | 0.7545 |
| Stacked Ensemble | 0.656 | 0.540 | 0.714 |

## Structural Validation
- Receptor: MAO-B (PDB ID: 2XFN)
- Molecular docking performed on top predicted compounds.
- Best docking score: -10.2 kcal/mol.

## Tools Used
- Python
- RDKit
- Mordred
- Scikit-learn
- XGBoost
- AutoDock Vina

## Authors  
Gauri Sunil Ingale  
Sanjana Agarwal
