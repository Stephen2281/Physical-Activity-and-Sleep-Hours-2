# GitHub Physical acitivity and Sleep hours README FILE 

Getting Started

To replicate this analysis, follow these steps

Prerequisites

This analysis was developed in R and requires several packages, all available on CRAN.
1.	R (version 4.0 or later recommended)
2.	RStudio 
Installation
1.	Clone the repository:
a.	bash
b.	git clone github.com
c.	cd physical-activity-sleep-analysis
Use code with caution.
2.	Install R packages: Open the R project file in RStudio, then run the following in the R console:
a.Install.packages ("knitr", "car, "haven", "nhanseA"))
Use code with caution.
Project Structure
The project is organized into logical folders to ensure a clear workflow:
Data: Contains the clean, processed datasets used for the analysis.
Data-raw: Stores the original, raw data files .
R: Contains custom R functions used in the analysis.
Analyses_code.rmd: Contains the main R scripts for data processing and analysis.
Output: ALL generated figures, tables, and final reports are saved as HTML. 
Data Sources and Processing
The primary data is sourced from NHANES Questionnaire dataset 2009-2010.
Variables of interest include Physical Activity (Yes/No), Sleep hours.
Data cleaning involves handling missing values, converting date formats, and merging disparate data files by Person ID and Date.
All data preprocessing steps are detailed in the analyses_code.rmd.
To reproduce the analysis from start to finish, run the scripts in the analyses folder in sequential order.
Key Findings
Physical activity is independently and significantly associated with 
longer self-reported sleep duration. This positive association persists 
even after controlling for key demographic factors (Age and Gender) and 
socioeconomic confounders (BMI, Education, and Household Income). 
Furthermore, the analysis indicates that the effect of physical 
activity on sleep duration is not significantly modified by age. 

Author
STEPHEN OSEI AMPONG

