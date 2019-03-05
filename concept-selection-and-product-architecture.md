## Prioritized Objectives and their Weightage:

|Objectives| Weightage|
|-|-|
|Safety|9|
|User friendly|7|
|Business purpose|8|
|Attractive|5|



## PUGH CHART
|Objectives|Weightage|Concept 1|Concept 2|Concept 3|Concept 4|
|:------|:--------|:--------|:--------|:--------|:--------|
|Safety|9| ++|  +| ++| Datum|
|User friendly	|7|++|	-|	+|	Datum|
|Business purpose|8|+	|+	|--|	Datum|
|Attractive|5|0|	-|	0|Datum|
|+ Score| |40  |17|25| 0 |
|-	Score	|0|12|	16|0	|
|Total	|	|40|	5	|9|

### Justifications:

|Design Idea No.|Objective|Score given| Justification|
|-|-|-|-|
|1|Safety|18| materials used are insulators and no physical components which might harm the user  |
| |User friendly|14| since it is very easy to use |
| |Business purpose|8| it is a paid game |
| |Attractive|0| Made of simple cardboard so it is less attractive |
|2|Safety|9| as hammer is used it may hurt sometimes |
| |User friendly|-7| the game processing is complicated as wee have to use hammer each time  |
| |Business purpose|8| it is a paid game |
| |Attractive|-5| due to involvement of pulley it is not a compact game|
|3|Safety|18| it is safe because it does not have any sharp edges. |
| |User friendly|7| as it involves app, it is easy to operate. |
| |Business purpose|-16|as gear mechanism is used,cost of manufacturing is high.  |
| |Attractive|0| as it is not compact,less attractive. |
|4|Safety|0| -|
| |User friendly|0|-  |
| |Business purpose|0|  -|
| |Attractive|0| - |


### Our chosen Design:
![1](https://user-images.githubusercontent.com/47086451/53181654-f9897f00-361d-11e9-9ecf-6d31bc81f855.jpeg)

![screenshot 9](https://user-images.githubusercontent.com/47086451/53182047-b380eb00-361e-11e9-9efa-8b7701c8bf47.png)
## Functions and Sub functions
|Functions|Sub Functions|
|-|-|
|Initiate the game by input|Select input|
| |Verify the input|
| |Time starts|
|Direct to play the game|Press the correct keys|
| |Count total wins|
| |Display the score|
|Compute the score|Display highest score|
| |If wins all rounds,extra attempt to be given|
| |Beep alert once the game is done|
| |If loses the game,display lost the game|

## Clustering the functions and sub functions:
![screenshot 11](https://user-images.githubusercontent.com/47086451/53186699-884ec980-3627-11e9-9806-a1f08358b77c.png)


## Identified subsystems list:
* Initiation unit.
* Game processing unit.
* Displaying output unit.
* Final score unit.


## Interaction Details:
**Initiation unit:**

|  |game processing unit|displaying output unit|final score unit|
|:-|:-|:-|:-|
|Energy interaction|1  | 0 |1  |
|Data interaction| 1| 0| 1|
|Material interaction| 0|0 |0 |
|Spatial Interaction|0 |0 |0 |

**Game processing unit:**

|  | initiation unit|displaying output unit|Final score unit|
|:-|:-|:-|:-|
|Energy interaction| 0 | 0 |0  |
|Data interaction| 1| 1|0 |
|Material interaction| 0|0 |0 |
|Spatial Interaction|0 |0 |0 |

**Displaying output unit:**

|  | initiation unit|game processing unit|Final score unit|
|:-|:-|:-|:-|
|Energy interaction| 0 | 0 | 0 |
|Data interaction| 0| 1| 1|
|Material interaction|0 | 0|0 |
|Spatial Interaction| 0| 0|0|


**Final score unit:**

|  | initiation unit|game processing unit|displaying output unit|
|:-|:-|:-|:-|
|Energy interaction| 1 |0  |0  |
|Data interaction| 0| 1|1 |
|Material interaction|0 |0 |0 |
|Spatial Interaction| 0| 0|1 |




