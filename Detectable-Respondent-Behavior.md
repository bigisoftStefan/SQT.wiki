## Anchoring
Basically this effect describes the tendency that a user selects the same answer option like he/she did before. For example if the user selects the last answering option (strongly disagree) there is a high possibility that the next answer will be the same. This circumstance can have a negative input for the data quality.
 
## Priming
The definition of the priming effect is almost identically to the anchoring effect with the exception of the user will choose the first answering option (strongly agree) instead of the last one.

## Don’t know answers
Given these answering options, some respondents tend to just select “don’t know” to avoid thinking about the question and select the easiest answer. Therefore respondents who will frequently choose this answer option can lead to poor data quality (_Zhang, C., & Conrad, F. (2014, July).Speeding in web surveys: The tendency to answer very fast and its association with straightlining. In Survey Research Methods (Vol. 8, No. 2, pp. 127-135)_.
 
## Conflicting answers
These answers will be detected with the help of so called trap questions to verify if the respondent is trustworthy. For example one question asks the respondent whether he/she is a vegetarian and the answers which was given is yes. Another questions asks the respondent whether he/she likes steaks and the given answer is also yes, then this will be detected as a conflicting answer. Such a respondent behaviour can lead to a very low data integrity. 

## Speeding
Speeding describes a behaviour where respondents rush through the survey without taking the time to carefully answer the questions. Speeding is measured by our tool as described in (M. Steinbrecher, J. Roßmann, and M. Bergmann, “The short-term campaign panel of the german longitudinal election study 2009: Design, implementation, data preparation, and archiving; version 5.0. 0,” 2015.) and represented as an index. This index value ranges from 0 (speeding) to 1 (no speeding) and is calculated as follows: In a first step, the median of the duration of all respondents who completed the whole survey is calculated. To dismiss runaway values the top 5 percent quantile is excluded for calculating the median. For respondents who have a respond time between the median and the top 5 percent quantile an index value of 1 will be assigned. For respond times between one second and the median, the index value is calculated by dividing time (in seconds) through the median:

     Speeding Index: Is = TRespondent/TMedian

Therefore, with decreasing response times (below the median) the index value will decrease. Based on the speed- ing index survey administrators and analysts can define a specific threshold for speeding detection.

## Straight lining
Straightlining analysis detects a behavioural pattern where respondents select the same response option consecutively when presented with several questions and identical response scales. A series of consecutive response options on identical scales on a single page is required for straightlining detection. The LongString index is defined as the longest string of the same response category on a single page and various cut off thresholds for the LongString index have been proposed (J. A. Johnson, “Ascertaining the validity of individual protocols from web-based personality inventories,” Journal of research in personal- ity, vol. 39, no. 1, pp. 103–129, 2005.). There- fore the presented tool allows survey administrators and analysts to define a threshold of their own choosing for straightlining detection. In addition to general straightlining, the presented tool detects and highlights two specific variants of straightlining: left edge straightlining and right edge straightlining, where a number of consecutive responses are detected in the left-most or right-most column in the response grid.
 
## Premature Termination 
The tool detects whether a respondent has fully completed the survey or abandoned it prematurely. This measure is calculated as the percentage of incomplete responses in relation to the total number of responses to the survey.