# Sprint 2: System for sliding of pen
## INPUTS:
### Sub-system
1.	Control of the motors for the movement of pen
2.	Movement of pen
### Tasks:
1.	Identify major sub-systems
*Control of the motors for the movement of pen
*Movement of pen 

2.	Identify interaction aspects
i)	Control of the motors for the movement of pen:
This sub-system is controlled by Arduino UNO.
ii)	Movement of pen:
This sub-system is responsible for movement of the pen.
3.	Detailing of identified sub-system:
i)	 Control of the motors for the movement of pen :
This sub-systems consists of two channel Relay. This is responsible for control of the movement of the pen to make patterns on the cylinder. This sub-system, based on the inputs provided by the Arduino board controls the motion of the motor in required (Clockwise and anti-clockwise) direction. The speed of rotation is basically controlled by the analog pin outputs.
The speed of the motion required is controlled by the analog output of Arduino (Range 0-1024).


### ii)	Movement of pen
This sub-system is responsible making the pen move in the required direction. This includes 30 RPM motor. The speed of the motion required is controlled by the analog output of Arduino (Range 0-1024).
4.	Make a ready test plan:


## OUTPUTS:
### 1.	Sub system identified:
i)	Control of the motors for the movement of pen
ii)	Movement of pen

### 2.	Details of interaction aspects:
i)	Control of the actuation on command of control unit:
This sub-systems consists of two channel Relays. This is responsible for control of the rotation unit of the CylenDesigner. This sub-system, based on the inputs provided by the Arduino board controls the motion of the motor in required (Clockwise and anti-clockwise) direction. The speed of rotation is basically controlled by the analog pin outputs.



ii)	Actuation of rotation:
This sub-system is responsible for providing the mechanical energy required for of cylinder. This includes 3.5RPM motor. The speed of the motion required is controlled by the analog output of arduino (Range 0-1024).
### 3.	3D model of sub-systems:




### 4.	Required electronic circuit diagram:


   ![capture20](https://user-images.githubusercontent.com/42351042/49519991-5059a500-f8c8-11e8-86eb-11b243755bd9.PNG)









### 5.	Required flowchart
            





 

### 6.	BOM

|Sl no|	Part name	|The material by which the part is made up of	|Description about the part	|Quantity required |Fabrication process if needed|
|---|---|----|------|-----|-----|
|1	|stepper motor 	|---	|---	|1	|--|
|2	|Micro controller   |---	|Arduino  uno		|1	|--|
|3	|Base	Hard Foam Board |-- |--	|50cm x30cm		|Cutting| 
|4	|Holders Acrylic sheet	|--- |--	|5	|Cutting|
|5 	 |Drive		 	|-- |ln98	|1 |--|
|6	|Jumper wires		|-- |--	|10	|---|
|7      |Bread board   |-- |---|1|
|8    | Adapter|---|12 volt|1|---|
|9  |Servo motor|---|SG 90 Tower Pro Micro Servo Motor|1|---|
|10|jumper wires|--|male to female|15|---|
7.	Test Plan
8.	Integration aspects details for next sub system




