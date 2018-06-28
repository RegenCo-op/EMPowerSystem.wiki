## Diagnostic Trouble Code Organizational Methodology 

**This section of the Wiki explains how to "break the code" so you know where in the Trouble Shooting section of this Wiki you need to go to start your diagnostics**

A Diagnostic Trouble Code (DTC, DTCs if plural) is a ten digit alpha numeric code that is set and stored in memory of one or more Modules.

They are set as a response to the following conditions: 

* Communication Bus fault  
* Input Sensor readings are out of their normal range
* Input Sensor readings are within range but not reading the value that is expected based upon actuator commands or readings from other sensors 
* Output Actuator measurable parameters out of their normal range
* Output Actuator measurable parameters within range but not reading the value that is expected based upon actuator commands or readings from other sensors



### How to read the code:

#### This is an example code : **00 | 02 | 01 | T1 | 13** 
As we go we  will break this code apart piece by piece.

The ten Code Digits are split into five Identifier Blocks of two Block Digits

##### Here it is as a table:

| Digit \  Identifier Block | Block 1 | Block 2 | Block 3 | Block 4 | Block 5 |
| --- | --- | --- | --- | ---- | --- |
| Block Digit | 1 , 2 | 1 , 2 | 1 , 2 | 1 , 2 | 1 , 2 |
| Code Digit | 0 , 1 | 2 , 3 | 4 , 5 | 6 , 7 | 8 , 9 | 
| Our Example | 0 , 0 | 0 , 2 | 0 , 1 | T , 1 | 1 , 3 | 
  

**T** is Code Digit 7 and it is Block Digit 1 in Block 4

**3** is the Code Digit 9 and is Block Digit 2 in Block 5

If each digit is represented by 0-9 and A-Z there are 10+26=36 possible combinations per digit.
Each Identifier Block having two digits of 36 possible combinations has a total  of 36*36=1296 possible combinations per Identifier Block 
This could be expanded further by including a-z and other ASCII symbols such as &,%,$,# etc.

##### Each Block represents the following:

| Identifier Block | Identifier Class |
| --- | --- |
| Block 1 | Network Identifier |
| Block 2 | Module Identifier |
| Block 3 | Sub/Slave Identifier |
| Block 4 | Component Identifier |
| Block 5 | Fault Identifier | 

#### **Identifier Class Descriptions:**

#### Block 1 : *The Network Identifier* 

Identifies the network the DTC was set on.
 
Not all DTCs are shared between all networks, only the networks associated with a DTC are shared the DTC.  

The Network Identifier is an assignment value. The Local Network must generate a unique Internet IP address number to identify itself.
This IP address number is then assigned the value 00 as its Network Identifier. Each External Network the Local Network integrates with will be assigned a Network Identifier in order by first contact.
So the first External Network integrated with would have its IP address assigned as 01, the second External Network integrated with would have its IP address assigned as 02 etc.

This information is stored on the Data Logger Sub-Module of the User Interface, Communications Hub, Setup and Diagnostics Module. 
A back up of this information is highly recommended in case of irrevocable damage to the Data Logger Sub-Module of the User Interface, Communications Hub, Setup and Diagnostics Module.  
 
##### As a table it looks like this:

| Network Identifier | Network IP address Example (not a real IP address) |
| --- | --- | --- | 
| 00                 | 127.255.255.255 (Local Network)                    |
| 01                 | 489.001.569.421 (first External Network)           |
| 02				 | 300.005.021.601 (second External Network)          |
| Etc.               | Etc.                                               |

#### Block 2 : *The Module Identifier* 

Identifies the module on the network that set the DTC.

Not all DTCs are shared between all Modules, only the Modules associated with the DTC and the User Interface, Communications Hub, Setup and Diagnostics Module are shared the DTC.

##### Current Module Identifiers are as followed:

| Module Identifier | Module Name |
| --- | --- | 
| 00                | User Interface Module                               |
| 01                | User Interface Hub, Setup and Diagnostics Module    |
| 02                | Thermal Collector and Fluid Storage Module          |
| 03                | Weather Monitoring Module                           |
| 04                | Photo-voltaic Charge Controller Module              |
| 05                | Wind Charge Controller Module                       |
| 06				| Battery Charge Monitor Module                       |
| 05                | Bio-Digester Module                                 |
| 06                | Bio-Reactor Module                                  |
| 07                | Greenhouse Module                                   |
| 08                | Garden Module                                       |
| 09                | Pond Module                                         |
| 10                | Aquaponics Module                                   |
| 11                | HVAC Module                                         |
| Etc. to 99        | Etc.                                                |

*As new Modules are created they will be added to this list.*

**Duplicate Modules**, for example if you have more than one green house, start with 0A and go up from there in steps of 100.

So #2 Greenhouse Module would be assigned the Identifier 0J

And #3 Greenhouse Module would be assigned the Identifier 4F 

##### Here it is as a table:

| Module Identifier | Module Name |
| --- | --- | 
| 0A                |#2 User Interface Module                               |
| 0B                |#2 User Interface Hub, Setup and Diagnostics Module    |
| 0C                |#2 Thermal Fluid Collector and Storage Module          |
| 0D                |#2 Weather Monitoring Module                           |
| 0E                |#2 Photo-voltaic Charge Controller Module              |
| 0F                |#2 Wind Charge Controller Module                       |
| 0G				|#2 Battery Charge Monitor Module                       |
| 0H                |#2 Bio-Digester Module                                 |
| 0I                |#2 Bio-Reactor Module                                  |
| 0J                |#2 Greenhouse Module                                   |
| 0K                |#2 Garden Module                                       |
| 0L                |#2 Pond Module                                         |
| 0M                |#2 Aquaponics Module                                   |
| 0N                |#2 HVAC Module                                         |
| Etc. to 3V        |#2 yet to be created module                            |
| 3W                |#3 User Interface Module                               |
| 3X                |#3 User Interface Hub, Setup and Diagnostics Module    |
| 3Y                |#3 Thermal Fluid Collector and Storage Module          |
| 3Z                |#3 Weather Monitoring Module                           |
| 4A                |#3 Photo-voltaic Charge Controller Module              |
| 4B                |#3 Wind Charge Controller Module                       |
| 4C				|#3 Battery Charge Monitor Module                       |
| 4D                |#3 Bio-Digester Module                                 |
| 4E                |#3 Bio-Reactor Module                                  |
| 4F                |#3 Greenhouse Module                                   |
| 4G                |#3 Garden Module                                       |
| 4H                |#3 Pond Module                                         |
| 4I                |#3 Aquaponics Module                                   |
| 4J                |#3 HVAC Module                                         |
| Etc.              | Etc.                            |

The Sub-System, Sub-Module or Slave-Module Identifier

**The Sub-System, Sub-Module or Slave-Module Identifier** identifies the Sub-System, Sub-Module or Slave-Module that set the DTC.

**The Sub-System Identifiers** are universal to all Modules and divide the Module into its three primary functions.

##### There are three Sub-System Identifiers:

| Sub-System Identifier | Sub-System Name |
| --- | --- |
| 00                    | Communication   |
| 01                    | Input           | 
| 02                    | Output          |

**A Sub-Module Identifier** is for any device connected to a Module that communicates via a Dedicated Communication Bus

##### Current Sub-Module Identifiers are as followed:

| Sub-Module Identifier | Sub-Module Name |
| --- | --- |
| 03                    | Data Logger Sub-Module
| 04                    | Ultrasonic Distance Sensor Sub-Module
| 05                    | Digital Temperature and Humidity Sensor Sub-Module
| Etc.                  | Etc.

**A Slave-Module** is identical (or performs the same main function) as the Master-Module that over-arches it. 
A Slave-Module can communicate on the Local Network the same as the Master-Module to allow for a Slave-Module to take over control if the Master-Module becomes inoperative in some way.

##### To allow the Sub-System and Sub-Module Identifiers of the Slave-Module the first Slave-Module Identifier digit is A and the second digit denotes the Sub-System or Sub-Module as follows:

| Slave-Module Identifier | Slave-Module Sub-System or Sub-Module Name
| --- | --- |
| A0                      | Slave-Module A Communication
| A1                      | Slave-Module A Input
| A2	                  | Slave-Module A Output
| Etc.                    | Etc.
| B0                      | Slave-Module B Communication
| B1                      | Slave-Module B Input 
| B2	                  | Slave-Module B Output 
| Etc.                    | Etc.    

#### **Component Identifier**        