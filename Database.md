# SUMMARY_REPO
* Contain all site operational, finance, and premier metrics.  The PREMIER_REPORITNG_PERIOD column contains a full date only for Premier metrics so we can display the ending reporting period date; all other metrics have a month and year.
* FK: Service, Metric_Name_Submitted
* FK: Service, Metric_Name_Submitted, Site


# BSC_MAPPING_FILE
* Mapping file that matches services with the raw metric names, know as metric_name_submitted, as well as which tabs these metrics shall appear on
* FK: Service, Metric_Name_Submitted

# BSC_PATIENT_EXPERIENCE_MAPPING
* Mapping file for processing patient experience data from raw questions to clean questions
* FK: Service, Question_Clean

# BSC_PATIENT_EXPERIENCE_REPO
* Contains all site patient experience data
* METRIC_NAME_SUBMITTED is created by unpivoting the columns SITE_MEAN, SITE_N, ALL_PG_DATABASE_RANK

     SITE_MEAN: METRIC_NAME_SUBMITTED = CONCAT(QUESTION_CLEAN, " - Score")

     SITE_N: METRIC_NAME_SUBMITTED = CONCAT(QUESTION_CLEAN, " - N")

     ALL_PG_DATABASE_RANK: METRIC_NAME_SUBMITTED = "Rank - All Hospitals"
* REPORTINGTYPE column differentiates between Monthly and YTD data
* For Monthly data the REPORT_DATE_START is the reporting month while for YTD data the REPORT_DATE_START is the beginning of the year
* FK: Service, Question_Clean

# BSC_TARGET_STATUS
* Contains the targets for site metrics that include operations, finance, and premier
* Target for finance data is within 2% of the budget, this need to be calculated on the fly 
* FK: Service, Metric_Name_Submitted, Site

# BSC_OVERTIME_MAPPING
* Used to process the Overtime data to map cost center groups back to their respective services
* FK: Cost_Center_Group, SITE

# BSC_REPORT_DATES_LPM
* Used to map individual reporting period end dates to a specific month.  This is only used for Premier metrics.
