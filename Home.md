# 1.Problem Definition
###  Need Statement - For an upcoming event in KLETECH, there is a need for a robot that can play musical instruments to entertain the audience.

## 1.1 Question and answer 
<p align="center">Table 1:Question and answer

|Sl No|Questions|Answers|Objective|
|--|--|--|--
|1|Should the machine be automatic or manual|The machine should be semi-automatic|Objective|
|2|Should the machine be user-interactive?|Yes, it should be user interactive|Objective|
|3|Should the machine be portable?|Machine should be portable|Objective|
|4|What should be the maximum weight of machine|Weight should be less than one kilogram|Constraint|
|5|What should be machines size|18 * 12 * 6 in inches|Constraint|
|6|How many tunes machine should play|Atleast two tunes|Constraint|
|7|What should be worktime of machine|One hour|Constraint|
|8|What should be the source of power|Main supply|Objective|
|9|What all other features you want in machine |* Different types of modes<br>* Good outlook <br>* machine Should use two sticks for playing tunes|Features|
|10|What should be the cost of machine|The cost should not exceed Rs.5000|Constraint|
## 1.2 Basic Survey and requirements
<p align="center">Table 2:Observation from literature survey

|Sl No|Observation from Surveys|Requirement|
|--|--|--|
|1|Weight of Machine|It should be less than 1 kg|
|2|No of operations|It should have 3 different modes|
|3|Cost|It should be under Rs.5000|
|4|No. of Tunes|It should play at least 2 tunes|
|5|Materials to be used|Materials used to build, must be non-toxic and light weight|

## 1.3 Identifying Client's Objectives
<p align="center">Table 3: Objectives identified

|Sl No|Objectives|
|--|--|
|1|Machine should be semi-automatic|
|2|Machine should be user interactive|
|3|Machine should be portable|
|4|Machine should power from main supply|


**_Problem definition 1.1-_** Design a user-friendly, portable and user-interactive xylophone bot.

## 1.4 Identify constraints

<p align="center">Table 4:Identified Constraints

|Sl No|Constraints|
|--|--|
|1|Weight should be less than one kilogram|
|2|Dimensions should not exceed 18 * 12 * 6 in inches|
|3|Machine should play at least two tunes|
|4|Machine should have a playtime of one hour|
|5|Budget should not exceed Rs.5000|

**_Problem definition 1.2-_** Design a user-friendly, portable and user-interactive xylophone bot. The bot should be approx 1 kg and the whole machine including the xylophone should have dimensions of 18 * 12 * 6 inches. The machine should play at least 2 tunes and the playtime should be of at least an hour. The budget should not exceed Rs.5000.

## 1.5 Establish Functions
<p align="center">Table 5:Identified Functions

|Sl No|Functions|
|--|--|
|1|Display 3 different modes|
|2|Selects any one mode|
|3|Repositioning of sticks| 
|4|Play tunes according to the mode|
|5|The tune repeats thrice in each mode|

**_Problem definition 1.3-_** Design a user-friendly, portable and user-interactive xylophone bot. The bot should be approx 1 kg and the whole machine including the xylophone should have dimensions of 18 * 12 * 6 inches. The machine should play at least 2 tunes and the playtime should be of at least an hour. The budget should not exceed Rs.5000.The machine should display 3 modes of operation, Mode 1- in which only first tune plays in repetition, Mode 2 - in which only second tune plays in repetition and Mode 3- in which both the tunes play one after each other, out of which the user can select any one mode. The machine should play tunes according to the mode.

# 2. Conceptual Design and Product Architecture
## 2.1 Establishing Functions

<p align="center">Table 6: List of all identified functions

|Sl No|Functions|
|--|--|
|1|Display 3 different modes|
|2|Selects any one mode|
|3|Reposition the sticks|
|4|Play tunes according to the mode|
|5|The tune should repeat thrice in each mode|
|6|After 3 repetition, user can select any other mode or stop|

## 2.2 Function tree
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-02-05%20at%2012.25.57%20PM.png)

## 2.3 Functional Clustering
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-02-05%20at%2012.37.17%20PM.png)
### 2.3.1 Sub Systems Identified
1. User-interaction Unit
2. Sticks handling unit
3. Xylophone handling unit
4. Casing

## 2.4 Establishing Means –Morphological Chart

##  ![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/12.JPG)