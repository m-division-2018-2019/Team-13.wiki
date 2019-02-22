# Product Architecture
## Glass Box Representation
![](https://user-images.githubusercontent.com/47136371/53158566-ed83ca00-35e9-11e9-9932-359ae6969554.png)

## Product Architecture
![](https://user-images.githubusercontent.com/47136371/53158701-42274500-35ea-11e9-826e-f4bacfa74a87.png)

## Glass Box with Clustering
![](https://user-images.githubusercontent.com/47136676/53197797-f653ba80-3640-11e9-95a6-a76f70ea4599.png)

## Components Hierarchy
![](https://user-images.githubusercontent.com/47136633/53194563-a4f3fd00-3639-11e9-9b4a-1a771dd08b4d.png)

## Identified sub system list:

|Sl.No|sub system name|
|-----|---------------|
|1|Controlling unit|
|2|Motional Unit|
|3|Attacking unit|
|4|Defencing unit|

 ### Subsystem 1
|                 |Subsystem 2 |Subsystem 3 |subsystem 4|
|-----------------|------------|---------|--------|
|Energy interaction|0|0|0|  
|Data interaction|1|0|0|
|Material interaction|0|0|0|
|Spatial interaction|0|0|0|


### Explanation:
 Sub1->Sub2 The instruction (signals)  given by the sub1 is followed by the sub2.
              
                


 ### Subsystem 2
|               |Subsystem 1  |Subsystem 3 |Subsystem 4|
|---------------|-----------------|-----------|---------|
|Energy interaction|0|0|0|
|Data interaction|1|0|0|
|Material interaction|0|0|0|
|spatial interaction|0|1|1|


### Explanation:
  Sub2->Sub1 : There is flow of data signals  which is decoded and  actions are performed.

  Sub2->Sub3 : Both  systems  go hand in hand and both are mounted on a single base.

  Sub2->Sub4 : Actions of both the systems go hand in hand and both are mounted on a single base.
                



 ### Subsystem 3
|                   |Subsystem 1  |Subsystem 2 |Subsystem 4|
|-------------------|------------|---------|--------|
|Energy interaction|0|0|0|
|Data interaction| 0|0|0|
|Material interaction|0|0|0|
|spatial interaction|   0|1|1|

### Explanation:
Sub 3->Sub 2 : The sub3 iS mounted on sub2 and hence its actions depend on sub2

Sub 3->Sub 4 : They are connected to the same sub 2
               

## Subsystem 4 
 
|          |Subsystem 1  |Subsystem 2 |Subsystem 3|
|----------|-------------|------------|-----------|
|Energy interaction|        0    |0   |0    |
|Data interaction| 0 | 0|0|
|Material interaction|0 |0|0|
|spatial interaction|0|1|1|

### Explanation:
Sub 4->Sub 3 : Sub 3 and sub 4 work hand in hand against the enemies
 
Sub 4->Sub 2 :   sub 4 is build and attached to  sub 2






        