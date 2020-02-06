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

![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/123.JPG?raw=true)

## 2.5 Concept generation
Concept 1
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-06%20at%2012.42.52%20(1).jpeg)

Concept 2
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/20200206_131127.jpg?raw=true)

Concept 3

![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-06%20at%2013.01.31%20(1).jpeg)

Concept-4
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/WhatsApp%20Image%202020-02-06%20at%2013.02.00.jpeg)


## 2.6 Concept Selection
### 2.6.1 Weightage to objective
|Objectives|Weightage|
|--|--|
|Ease of use|6|
|Portability|3|
|Speed of stick movement|9|
|Cost|4|

### 2.6.2 Pugh Chart

|Objectives|Weightage|Concept 1|Concept 2|Concept 3|Concept 4|
|--|--|--|--|--|--|
|Ease of use|6|++|DATIVE|-|-|
|Portability|3|+|DATIVE|-|-|
|Speed of stick movement|9|+|DATIVE|-|0|
|Cost|4|+|DATIVE|++|+|
|+Score|||0||||
|-Score|||0||||
|Total||28|0|-10|-5|

## Justification 

|Concept No.|Objective|Score Given|Justification|
|--|--|--|--|
|1|Ease of use|++| It involves input by keyboard|
||Portability|+|It is light-weight and includes small parts|
||Speed of stick movement|+|Since it involves usage of servo motors, the movement of sticks are fast|
||Cost|++|It involves usage of 4 motors|
|||||
|2|Ease of use|DATIVE |DATIVE|
||Portability|DATIVE|DATIVE|
||Speed of stick movement|DATIVE|DATIVE|
||Cost|DATIVE|DATIVE|
|||||
|3|Ease of use| -| It involves the Meachanisum which is difficult to maintain |
||Portability|-|It involves a rack and pinion mechanism which |
||Speed of stick movement|-|The movement of sticks is comparatively slower because of the mechanism involved|
||Cost|+|It involves usage of 1DC motor and 1 Servo motor which is comparatively cheaper|
|||||
|4|Ease of use| -| It’s maintenance requires the same effort as the idea 2 |
||Portability|-|It is not that that portable|
||Speed of stick movement|0|Vertical motion with the help of DC Motor is faster|
||Cost|+|It involves usage of 2 servo motors and 2 DC motor|