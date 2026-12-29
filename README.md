# ICD-coded_multimorbidity-weighted-index
This repository contains code for the ICD-9/10-CM coded version of the multimorbidity-weighted index (MWI) developed by Dr. Melissa Y. Wei at the David Geffen School of Medicine at the University of California, Los Angeles.

# Description of MWI
The multimorbidity-weighted index (MWI) developed by Melissa Wei is a measure of multimorbidity built for claims and EHR data and uses ICD-9/10-CM codes. The index is a comprehensive and patient-centered measure of multimorbidity/comorbidity, including 94 chronic conditions weighted to impact on physical functioning.

# Relevant publications 
Original MWI development and internal validation: Wei MY, Kawachi I, Okereke OI, Mukamal KJ. Diverse cumulative impact of chronic diseases on physical health-
related quality of life: implications for a measure of multimorbidity. Am J Epidemiol. 2016;184(5):357-365. PMID:
27530335.

MWI external validation: Wei MY, Kabeto M, Langa KM, Mukamal KJ. Multimorbidity and physical and cognitive function: performance of a
new multimorbidity-weighted index. J Gerontol A Biol Sci Med Sci. 2018;73(2): 225-232. PMID: 28605457.

Development and validation of MWI for ICD-9-CM coded data: Wei MY, Ratz D, Mukamal KJ. Multimorbidity in Medicare beneficiaries: performance of an ICD-coded
multimorbidity-weighted index. J Am Geriatr Soc. 2020;68(5):999-1006. PMID: 31917465.

Development and validation of MWI for ICD-10-CM coded data: Wei MY, Leis AM, Vasilyev A, Kang AJ. Development and validation of new multimorbidity-weighted index for ICD-10-coded electronic health record and claims data. BMJ Open. 2024. Feb 15;14(2):e074390. doi: 10.1136/bmjopen-2023-074390. PMID: 38365301.

# Using code
The code for MWI includes equivalent versions across SAS, R, or python. Condition case ascertainment for each of the 94 chronic conditions in the index are based on ICD-9-CM and ICD-10-CM codes. The R and python code call in a csv file of relevant ICD codes, while the SAS file is self-contained. All versions of the code pull relevant ICD codes to ascertain case yes/no, assign weights to each condition, and include a summation procedure to calculate one MWI score for each individual in the researcher-specified cohort. 

Users will need to alter code to match their desired cohort inclusion criteria and dates (years) in which to search for chronic conditions. ICD-10-CM codes cover cohort years after the 2015 ICD transition. Longer lookback periods allow for more comprehensive capture of chronic condition burden, and MWI conditions are carried forward as cases once diagnosed. The exception is seven reversible conditions (thyroid nodule, goiter; malnutrition; peptic ulcer; 
coagulopathy; cataract; fluid and electrolyte disorders; interstitial cystitis, other cystitis) for which diagnosis must be in the most recent one year. 

# Terms of Use

The Multimorbidity-Weighted Index (MWI) was developed by Melissa Y. Wei, MD, MPH, MS. 
Software implementation and dissemination infrastructure were developed by the MWI team, including Ashley Kang, Arseniy Vasilyev, Anne Wang, Lucia Chen, and Alexandra Klomhaus. 
Please cite associated MWI publications and acknowledge use of the official MWI codebase in manuscripts, presentations, and other dissemination products.

**This repository, code, algorithms, documentation, and associated materials are provided for research and academic use only. Unauthorized redistribution, modification, sublicensing, or commercial use without prior written permission is prohibited. Please retain all copyright and citation notices in derivative works or shared copies.**

# Contact 
For substantial methodological adaptations, implementation support, or collaborative opportunities, please contact: 

Melissa Y. Wei, MD, MPH, MS

UCLA Division of General Internal Medicine & Health Services Research // VA Greater Los Angeles Healthcare System

mywei[at]mednet.ucla.edu
