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
* Logic to create METRIC_NAME_SUBMITTED:
     `(Metric_Name_Submitted = ifelse(Metric %in% "Site_Mean",
                                                paste0(Question_Clean, " - Score"),
                                                ifelse(Metric %in% "Site_N" & Incl_N,
                                                       paste0(Question_Clean, " - N"),
                                                       ifelse(Metric %in% "All_PG_Database_Rank" &
                                                                Incl_AllHosp_Rank,
                                                              "Rank - All Hospitals",
                                                              NA))))`
* FK: Service, Question_Clean

# BSC_TARGET_STATUS
* Contains the targets for site metrics that include operations, finance, and premier
* FK: Service, Metric_Name_Submitted, Site

# BSC_OVERTIME_MAPPING
* Used to process the Overtime data to map cost center groups back to their respective services
* FK: Cost_Center_Group, SITE

# BSC_REPORT_DATES_LPM
* Used to map individual reporting period end dates to a specific month.  This is only used for Premier metrics.
