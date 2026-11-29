# AI Implementation Plan

### 1\. Research Question

How does drug sensitivity differ between the lung adenocarcinoma cell lines A549 and HCC827 using the GDSC2 dataset?

### 2\. Project Objective

The objective of this project is to compare the drug sensitivity profiles of A549 and HCC827 using publicly available data from the Genomics of Drug Sensitivity in Cancer (GDSC2) database. Drug sensitivity will be evaluated using the natural logarithm of the half-maximal inhibitory concentration (LN_IC50).

The analysis will compare the overall drug sensitivity profiles of the two cell lines and identify the top 10 drug IDs associated with the greatest sensitivity in either cell line.

### 3\. AI Implementation Strategy

The project will follow a Human + AI approach using ChatGPT to assist with the development, implementation, explanation, and refinement of the R analysis pipeline.

The research question, analytical objectives, methodological decisions, and visualization preferences will be determined collaboratively, with the user reviewing and approving each step before proceeding. AI-generated code will be executed and evaluated in CoCalc, with modifications made as requested by the user and as necessary based on the resulting outputs.

### 4\. Analysis Implementation Plan

<span style='color:#3f51b5'>_**Step 0 — Data Preparation**_</span>

\- Download the GDSC2 processed fitted dose-response dataset and raw screening dataset.

\- Organize the datasets within the project directory.

\- Use AI assistance to establish the appropriate terminal commands for extracting the raw screening dataset.

<span style='color:#3f51b5'>_**Step 1 — Import and Inspect Datasets**_</span>

\- 1A: Load the required R libraries and import the processed fitted dose-response dataset.

\- 1B: Inspect the structure and column names of the raw screening dataset.

\- 1C: Efficiently import only the columns required for screening quality control.

<span style='color:#3f51b5'>_**Step 2 — Filter Datasets**_</span>

\- 2A: Filter the processed dataset to retain A549 and HCC827.

\- 2B: Filter the raw screening dataset to retain screening measurements associated with the same two cell lines.

<span style='color:#3f51b5'>_**Step 3 — Identify Shared Drugs**_</span>

\- 3A: Extract drug IDs, drug names and LN_IC50 values for each cell line.

\- 3B: Check for duplicate drug IDs within each cell line.

\- 3C: Match shared drugs between the two cell lines using their drug IDs.

<span style='color:#3f51b5'>**Step 4 — Quality Control of LN_IC50 Values**</span>

\- 4A: Identify missing and non-finite LN_IC50 values.

\- 4B: Retain only shared drugs with valid LN_IC50 values in both cell lines.

<span style='color:#3f51b5'>_**Step 5 — Quality Control of Raw Screening Data**_</span>

\- 5A: Extract negative and positive control measurements, calculate control statistics and identify eligible screening plates.

\- 5B: Calculate the Z′-factor, signal-to-noise ratio (SNR) and coefficient of variation (CV) using formulas provided in the course materials.

\- 5C: Summarize the quality control metrics for each cell line.

<span style='color:#3f51b5'>_**Step 6 — Drug Sensitivity Analysis**_</span>

\- 6A: Establish a consistent drug order and common color scale across both cell lines.

\- 6B: Generate a heatmap representing the drug sensitivity profile of A549.

\- 6C: Generate a corresponding heatmap for HCC827 to enable direct visual comparison.

<span style='color:#3f51b5'>_**Step 7 — Drug Ranking**_</span>

\- 7A: Rank the shared drugs according to the lowest LN_IC50 value observed in either cell line and select the top 10 drug IDs for further analysis.

<span style='color:#3f51b5'>_**Step 8 — Data Visualization of the Top 10 Drugs**_</span>

\- 8A: Prepare the top 10 drugs for visualization, establish consistent ordering and determine common heatmap color scale limits.

\- 8B: Generate a heatmap representing A549 sensitivity to the top 10 drugs.

\- 8C: Generate a corresponding heatmap for HCC827.

\- 8D: Generate a grouped bar graph directly comparing the LN_IC50 values of the top 10 drugs between the two cell lines.

### 5\. Human and AI Responsibilities

<span style='color:#3f51b5'>**Human responsibilities:**</span>	                                                         <span style='color:#3f51b5'>**AI responsibilities:**</span>

Define the research question and project objectives.	                 Assist with organizing the analysis pipeline.

Select the datasets and cell lines.	                                                 Assist with implementing the selected analytical methods in R.

Review and approve analytical decisions.	                                 Generate and explain R code.

Provide course-specific quality control formulas.	                         Translate the formulas into computational operations.

Execute the code in CoCalc and inspect the outputs.	                  Assist with troubleshooting and code refinement.

Determine visualization preferences.	                                          Implement and modify the visualizations.

Interpret the biological significance of the results.	                          Assist with explaining analytical outputs and identifying limitations.

Verify the final analysis and its reproducibility.	                          Assist with organizing and documenting the finalized pipeline.

### 6\. Verification of AI-Generated Outputs

AI-generated code will be verified through execution in CoCalc and inspection of the resulting datasets, numerical outputs, and visualizations.

Verification will include checking dataset dimensions, column names, duplicate drug IDs, missing and non-finite values, the number of shared drugs, eligible screening plates, calculated quality control metrics, drug rankings, and the consistency of the generated visualizations.

Code will be reviewed and refined throughout the analysis to ensure that each computational operation corresponds to its intended analytical objective.

### 7\. AI Transparency and Documentation

All relevant AI interactions will be documented in an AI Interaction Log containing clarified user prompts, finalized AI-generated code, requested modifications, and verification results.

A public link to the original ChatGPT conversation history will also be provided to ensure transparency. The finalized analysis notebook will contain the complete sequential pipeline, including comments explaining the computational operations and instructions for obtaining the required raw screening dataset.

