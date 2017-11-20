## Survey Completion
The program will detect whether or not a respondent has completed the survey till the end. 

## Speeding
Speeding will be measured as mentioned in the paper of _Markus Steinbrecher, Joss Rossmann and Michael Bergmann (2009)_ and represented as an index. This index value ranges from 0 (speeding) to 1 (no speeding) and will calculated as follows:
The median of the duration from all respondents who completed the whole survey will be calculated (to dismiss some runaway values the top 5 quantile will be excluded for calculating the median).
For the respondents who have a respond time between the median and the top 5 per cent quantile an index value of 1 will be assigned. For respond times which were between one second and the median, the index values will be calculated by dividing time (in seconds) through the median.

    I_s= T_Respondent / x

Formula 1. Calculating the speeding index.
 
Therefore if the respondent needs less time (the respond time is below the median) the index value will decrease.
 
## Other effects
To measure the other mentioned effects, the index, which was introduced in the subsection ‘Speeding’, will also be used here. The index is based on the calculation of the relative frequency and will be calculated as described below: 
*  	The program detects respondent action.
*  	Each of them has an own counter to detect how often they appear.
*  	To calculate the index for each respondent action the counter of each effect will be divided through the amount of questions.
*  	Thereafter a value between 0 (respondent action will be detected on each question – low data quality) and 1 (respondent action is not detected at all – high data quality) will be the result.

    I_n=1-Count_n / Questions

Formula 2. Calculating other indices.

In the following a more detailed description of the respondent actions will be given.

## Priming, Anchoring, Straight lining and Don’t know effects
At least three consecutive answers from the respondents must be available to cover these effects. Furthermore if there are less than three questions available there will be no calculation of the above mentioned effects.
Calculation of Quality Scores
The overall quality score of each respondent will be calculated as a sum of each of the indices described above. If the overall index is near 1 a very high degree of data quality is reached. In contrast to that, if the index is near 0 the data quality is very low. The quality score will be converted into a percentage value for the Web GUI. 

    I_o{sum 1 to 7} = In/7
Formula 3. Calculating the overall score.
