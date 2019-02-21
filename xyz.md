**Identified sub system list:**

|Sl.No|sub system name|
|-----|---------------|
|1|Controlling unit|
|2|Motional Unit|
|3|Attacking unit|
|4|Defencing unit|

              **subsystem 1**
|                 |Subsystem 2 |Subsystem 3 |subsystem 4|
|-----------------|------------|---------|--------|
|Energy interaction|0|0|0|  
|Data interaction|1|0|0|
|Material interaction|0|0|0|
|Spatial interaction|0|1|1|


**Explanation**:
                Sub1->Sub2 The instruction (signals)  given by the sub1 is followed by the sub2.
              
                



              **subsystem 2**
|               |Subsystem 1  |Subsystem 3 |Subsystem 4|
|---------------|-----------------|-----------|---------|
|Energy interaction|0|0|0|
|Data interaction|1|0|0|
|Material interaction|0|0|0|
|spatial interaction|0|1|1|


**Explanation:**Sub2->Sub1 There is flow of current due to which the actions take place.
                Sub2->Sub3 There is flow of current due to which the actions take place.
                Sub2->Sub1 There is device(material) through which it receives the commands
                Sub2->Sub3 This both actions go hand in hand and both are mounted on a single bot.
                


        **Subsystem 3**  
|                   |Subsystem 1  |Subsystem 2 |Subsystem 4|
|-------------------|------------|---------|--------|
|Energy interaction|0|0|0|
|Data interaction| 0|0|0|
|Material interaction|1|0|0|
|spatial interaction|   0|1|1|

**Explanation**:Sub 3->Sub 1 T  
                Sub 3->Sub 2
                Sub 3->Sub 2

         **Subsystem 4**  
|          |Subsystem 1  |Subsystem 2 |Subsystem 3|
|---------|------------|---------|--------|
|Energy interaction|0|0|0|
|Data interaction|  |     ||
|Material interaction|      ||||
|spatial interaction|   |     |||

**Explanation**:






        