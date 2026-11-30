# Comparative Drug Sensitivity Analysis of A549 and HCC-827 Lung Cancer Cell Lines Using GDSC2 Datasets

##  1. Project Overview

This project was developed as part of the BIOM/CIS/MTR 5350 Bioinformatics course at the University of Pennsylvania. The objective is to investigate differences in drug sensitivity between two human lung adenocarcinoma cell lines, A549 and HCC-827, using publicly available high-throughput drug screening data from the Genomics of Drug Sensitivity in Cancer (GDSC2) dataset. The research question is: **How does drug sensitivity differ between lung adenocarcinoma cell lines (A549 and HCC-827) using the GDSC2 dataset?**

Drug sensitivity is evaluated using LN_IC50 values, with lower values indicating greater sensitivity to a drug. The analysis compares 278 shared drug entries and further investigates the top 10 entries ranked by their lowest LN_IC50 values across either cell line.

## 2. Repository Organization

- **Data_Raw**: Directory containing the GDSC2 processed dataset (fitted dose-response) and designated location for the raw screening dataset.
- **Results_Images**: Directory containing quality control formula images and copies/images of the main analytical outputs.
- **Final_Project_Drug_Sensitivity_Analysis.ipynb**: Jupyter Notebook containing the complete R analysis pipeline, explanations, and visualizations.
- **Final_Project_Report.pdf**: Final project write-up containing introduction, rationale, methods, dataset description, results, interpretation, figures, and references. 
- **AI_Chat_History.md**: Documentation of AI-assisted project development, including an AI interaction log of the project pipeline and the original chat history. 
- **AI_Implementation_Plan.md**: AI-assisted analytical implementation plan.

## 3. Data Sources

The datasets used in this project were obtained from the Wellcome Sanger Institute through the Cell Model Passports database. 

- [Cell Model Passports Dataset Downloads](https://cellmodelpassports.sanger.ac.uk/downloads)
- [GDSC Drug Sensitivity Documentation](https://depmap.sanger.ac.uk/documentation/datasets/drug-sensitivity/)

Two datasets are used:

- **GDSC2_fitted_dose_response_27Oct23.xlsx**: Processed fitted dose-response data used for drug matching and drug sensitivity analysis. This file is included in the Data_Raw/ directory.
- **GDSC2_public_raw_data_27Oct23.zip**: Raw screening data used to evaluate experimental quality through negative and positive control measurements. This file must be downloaded separately because it exceeds GitHub's individual file size limit. Instructions on how to download are given in Step 0 (Dataset Preparation) of the Final_Project_Drug_Sensitivity_Analysis.ipynb notebook.

## 4. Software and Requirements: 

The analysis was developed in a Jupyter Notebook using R within Cocalc.ai.

The following R libraries are required:

- readxl
- dplyr
- tidyr
- ggplot2
- data.table

A Unix terminal is required for the dataset preparation step (Step 0). Install the required R libraries before running the notebook code cells.

## 5. Instructions for Reproducing the Analysis

### A. Clone the Repository

Copy the repository URL from the GitHub code menu:

```bash
git clone <https://github.com/kristi-civici-bio/BIOM_CIS_MTR_5350_Final_Project.git>
```
Navigate into the cloned repository directory.

### B. Prepare the Raw Screening Dataset

Follow the instructions provided in Step 0 (Dataset Preparation) of the **Final_Project_Drug_Sensitivity_Analysis.ipynb** notebook to download and extract the GDSC2 raw screening dataset (**GDSC2_public_raw_data_27Oct23.csv**).

### C. Execute the Analysis

Make sure to open the **Final_Project_Drug_Sensitivity_Analysis.ipynb** in a Jupyter Notebook environment with an R kernel, such as Cocalc.ai. Execute the R code cells sequentially from Step 1 through Step 8 to reproduce the analysis and visualization.

## 6. Analysis Workflow

- **Step 0**: Dataset Preperation
- **Step 1**: Data Import
- **Step 2**: Data Filtering 
- **Step 3**: Drug Matching
- **Step 4**: Quality Control (QC) LN_IC50 Values
- **Step 5**: Quality Control (QC) Raw Screening Data
- **Step 6**: Drug Sensitivity Analysis
- **Step 7**: Drug Ranking
- **Step 8**: Data Visualization

Quality control of the processed data evaluates missing and non-finite LN_IC50 values. Quality control of the raw screening data evaluates the Z'-factor, signal-to-noise ratio (SNR), and coefficient of variation (CV).

## 7. Analytical Outputs

The notebook generates the following main analytical outputs:

- A549 drug sensitivity heatmap for 278 shared drug entries.
- HCC-827 drug sensitivity heatmap for 278 shared drug entries.
- Top 10 drug ranking table.
- A549 top 10 drug sensitivity heatmap
- HCC-827 top 10 drug sensitivity heatmap
- Grouped bar graph comparing the top 10 drug entries between both cell lines.

Copies of these outputs and the quality control formula images are available in the Results_Images/ directory. All analytical outputs can be reproduced by executing the notebook. The saved result images are provided for reference and are not required to perform the calculations or code cells.

## 8. AI Usage and Documentation

This project was developed using a Human + AI approach. ChatGPT assisted with analytical planning, R code development, troubleshooting, and explanations of certain computational methods/decisions. The human researcher guided the analytical decisions, reviewed/formated the code and comments, verified the outputs, and interpreted the results. The following documents in the repository provide additional information regarding AI usage:

- **AI_Chat_History.md**
- **AI_Implementation_Plan.md**