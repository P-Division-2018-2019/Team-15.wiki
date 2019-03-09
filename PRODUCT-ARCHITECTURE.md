**# GLASS BOX ::**

 ![](https://user-images.githubusercontent.com/46952999/53479277-afc9ea00-3a9e-11e9-8c22-7ec9728f047b.png)



SUB-SYSTEMS LIST:

|SL.NO|SUB-SYSTEM NAME |
|-----|----------------|
|1.   | INITIALISATION |            
|2.   |         DATA AUTHENTICATION       |
|3.   |         PROCESSING       |

**COMPONENTS HIERARCHY :**

![](https://user-images.githubusercontent.com/46949869/53487577-ea894d80-3ab1-11e9-9910-5214c4aadc88.png)

**INTERACTION DETAILS:**

**MATERIAL INTERACTIONS:**
Solids,liquids and gases that flow from one sub-system to next sub-system.

**ENERGY INTERACTIONS:**
Energies that must be transmitted or shielded between sub-systems.

**DATA INTERACTIONS:**
Signals(tactile, acoustic, electrical, visual, etc.)that must be processed from one sub-system to the next sub-system.

**SPACIAL INTERACTIONS:**
Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the sub-systems.

**SUB-SYSTEM 1:**

|SL.NO|            |SUB-SYSTEM 2|SUB-SYSTEM 3|
|-----|------------|------------|------------|
|1.|ENERGY INTERACTION| NO |YES  |   
|2.|DATA INTERACTION| NO |NO  |  
|3.|MATERIAL INTERACTION| NO |  YES|  
|4.|SPATIAL INTERACTION| NO | YES |  

EXPLANATION:
The 2nd stepper motor starts functioning after the 1st stepper motor completes its task.The initial straight rod is passed from sub-system 1 to sub-system 3 for the purpose of bending.The cylindrical rod which pops up and down helps in bending of rod.

**SUB-SYSTEM 2:**

|SL.NO|            |SUB-SYSTEM 1|SUB-SYSTEM 3|
|-----|------------|------------|------------
|1.|ENERGY INTERACTION| NO | NO |    
|2.|DATA INTERACTION|  NO| YES |  
|3.|MATERIAL INTERACTION|NO  | NO |  
|4.|SPATIAL INTERACTION|  NO| NO |  

EXPLAINATION : Data is passed from PC to ARDUINO MEGA 2560 through ARDUINO MEGA IDE for bending of rod.

**SUB-SYSTEM 3:**

|SL.NO|            |SUB-SYSTEM 1|SUB-SYSTEM 2|
|-----|------------|------------|------------|
|1.|ENERGY INTERACTION| YES | NO |    
|2.|DATA INTERACTION|  NO| YES |  
|3.|MATERIAL INTERACTION| YES |  NO|  
|4.|SPATIAL INTERACTION|  YES| NO | 

EXPLAINATION : After the validation of code the action of bending takes place by the means of solid cylindrical rod and spur gears. The initial rod after getting passed from sub-system 1 attains sub-system 3 for undergoing bending.The stepper motor starts functioning and the solid cylindrical rod(undergoing to and fro motion) interacts with the straight rod and bends it accordingly once the code-validation is done successfully.

**FUNCTIONAL TREE V/S COMPONENTS HIERARCHY**

![](https://user-images.githubusercontent.com/46952999/53825912-6d704380-3f9d-11e9-8459-34c066a4144f.png)

![](https://user-images.githubusercontent.com/46952999/54071305-c6d3bd80-4290-11e9-9a89-92ef9c4c5290.png)

