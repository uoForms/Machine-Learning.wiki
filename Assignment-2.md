In this assignment we have to do mining of crime data using R. For this we would utilize the City of Chicago’s crime data (one year prior to present) available at https://data.cityofchicago.org/Public-Safety/Crimes-One-year-prior-to-present/x2n5-8w5q/data
1.	**Export the data** from https://data.cityofchicago.org/Public-Safety/Crimes-One-year-prior-to-present/x2n5-8w5q/data
2.	**Import the data** to R.
3.	**DATA EXTRACTION AND PREPROCESSING**: We should first know the structure of data before analysing the data. Following commands can be helpful:
* str() – to view the structure of dataset. For example, str(crime.data)
* summary() – to identity the general summary of the data. For example, summary(crime.data)
4.	**VISUALIZING THE TREND OF CRIME IN CHICAGO**: The approximate date and time stamp of the crime incidence happened as be given by date of occurrence. Following functions can be useful:
* head () – shows the first few observations of the data/column. For example, head(crime.data$date)
* as.POSIXlt () – to make R recognize that it is a date.
* library (chron) – to change the date to the format we want.


(i)   **Time of the day that has the most number of crime**
(ii)  **What type of crime is committed in the most**
(iii) **Days of the week and Month of the year that has the highest number of crimes**

For more information, please refer https://www.researchgate.net/publication/277020625_CRIME_MINING_AND_INVESTIGATION_USING_R