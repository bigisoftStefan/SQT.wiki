At first glance the tool offers an end user administration, an overview of the available online surveys, a more detailed view on the online survey composed of an overall view about the respondent actions and the quality score and a more detailed view including the possibility to disable responses from further statistical computation. Furthermore the end user has the opportunity to compare two online surveys to get a quick overview about the differences in terms of quality and to set different priorities for the different kinds of non respondent behavior. This tool can handle the different respondent behavior as described in [negative respondent behavior.](https://github.com/bigisoftStefan/SQT/wiki/Detectable-Respondent-Behavior)

## End User Administration
Before the end user can use the software product for his/her purpose the end user has to perform a registration process. Thereafter the end user has the opportunity to use all features of the software product. Furthermore there is the possibility to set a new user password or if the end user has forgotten his/her password a forgotten password function would be available if needed.

## Available Online Surveys
After the end user’s successful login he/she will be redirected to the available online survey view (see Figure 1).

![](https://github.com/bigisoftStefan/SQT/blob/master/Available_onlineSurveys.jpeg)
Figure 1.Available online surveys view.

This view gives the end user a summary of his/her available online surveys, which were stored in the database. On the top of the page there is a simple toolbar, where the end user has the opportunity to change his/her profile.

At the top of the table the end user has the possibility to add a new online survey or to use the filter option to search for a specific item in the table view. For adding a new survey the end user has to select which negative respondent behaviour should be monitored and to finalize this step the end user has to select a json file where the necessary data will be present. Each of the selected negative respondent behaviour will be calculated as described in .
 
The table view has different attributes; most of them are self-explaining, except the action section. The first (blue) button of the action section redirects the end user to a more detailed view – the so-called survey overview – about his/her online survey. With the help of the green button next to the blue one the end user has the opportunity to export the selected online survey into a CSV file and to import this file later on into different statistic programs like R or IBM SPSS. The last button in the action section is to remove the selected online survey from the current view.
 
## Survey Overview
In the survey overview (see Figure 2) the end user has the possibility to see the quality score of his/her survey at a glance with the help of a pie chart. Furthermore on the bottom of the page there is a table listing the defined respondent actions with their probability of occurrence. This probability will be calculated to display a percentage value (see formula 1). On the one hand a higher percentage value represents a respondent action, which has a significant influence on the data set and was detected very often. On the other hand a low percentage value for a given respondent action represents that this action is not significant for this current data set (only the completed respondent action has an opposite behaviour). In addition there is the possibility to click on the different respondent actions to get directly into the details view, which only shows respondents where this respondent action was detected. To get a more detailed view about this data set the end user has also the possibility to see in detail at which questions this respondent action was detected by the software. In the data quality column a high percentage means a high quality and a low percentage means a low quality of the current data set.

    O_%=(1-Index_j)*100

Formula 1. Calculating the output percentage.

The end user has the possibility to set different threshold (tolerant, moderate and strict) limits for each of the respondent actions to manipulate the overall quality score.
 
Furthermore the end user has also the possibility to compare another added online survey against the current one. To get a quick overview about the quality differences between them.

![Survey overview](https://github.com/bigisoftStefan/SQT/blob/master/Survey_overview.jpeg)
Figure 2.Survey overview.

## Survey Details
If the end user wants a more detailed view on the respondent behaviour of the current online survey there is the possibility to switch to the details view (see Figure 3). In this view each respondent data is listed in a more detailed view and in addition he/she gets the information of the respondent action for the current data by clicking on the details button. With the help of the evaluated checkbox the end user has the opportunity to dismiss a respondent data from the calculation of the quality score and after the selection process the quality score will be recalculated based on the actual data set. 

![Survey details](https://github.com/bigisoftStefan/SQT/blob/master/survey_detailes.jpeg)
Figure 3. Survey details view.