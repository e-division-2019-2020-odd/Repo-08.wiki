## Problem Definition:
> The walking bot should work by the instruction given through remote control and the shape,it should be quadruped.The battery of bot can be recharged through electrical and the people above 6 years can easily use the bot.And the battery backup is of 6-7 hours and can be used in both indoor and outdoor.And the cost of the bot should not exceed Rs.7000 and it should be compact.It's weight should not exceed 1000 grams and size should not exceed 1*1 feet .This bot is used for learning and entertainment purpose and it should be to work for long duration.It should turn around when is stopped by the obstacles and indicate by producing some sound.And it should be able to fold to make it as compact as possible and there should be speed controlling option and there should be inbuilt device to record the different walking patterns/styles

![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/Scan.jpg?raw=true)
![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/Shreyash.jpeg?raw=true)
![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/Aakash.jpeg?raw=true)
![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/lavanya.jpeg?raw=true)
Design 1:
  ![](github.com/e-division-2019-2020-odd/Repo-08/blob/master/Shreyash.jpeg?raw=true)
Design 2:
 ![](//github.com/e-division-2019-2020-odd/Repo-08/blob/master/Scan.jpg?raw=true)
Design 3:
 ![](//github.com/e-division-2019-2020-odd/Repo-08/blob/master/download.png?raw=true)
Design 4:
 ![](//github.com/e-division-2019-2020-odd/Repo-08/blob/master/Aakash.jpeg?raw=true)


 Below are the identified and prioritized objectives:
 1: Usage on different kinds of terrain
 2: Good battery backup
 3: Compact and easy to carry
 4: Easily controllable
 5: Cost

Assign Weightage for the stated objectives:

|Objectives|Weightage|
|---|---|
|Usage on different kinds of terrain|10|
|Good battery backup|9|
|Compact and easy to carry|7|
|Easily controllable|6|
|Cost|4|

## PUGH Chart

|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---|---|---|---|---|
|Usage on different kinds of terrain(Stability)|++|+|Datum|+|
|Good battery backup|+|+|Datum|0|
|Compact and easy to carry|+|0|Datum|--|
|Easily Controllable|-|+|Datum|0|
|Cost|0|-|Datum|-|
|+Score|36|25|0|10|
|-Score|6|4|0|18|
|Total|||0||
### The Best concept selected is Design Idea 1.

## Justification of PUGH Chart
|Design Idea No.|Objective|Score given|Justification|
|---|---|---|---|
|1|Usage on different kinds of terrain|++|The design of the limbs of the bot is such that it can traverse any terrain|
||Good battery backup|+|The battery of the bot is a high power supplying Li-Poly battery|
||Compact and easy to carry|+|The bot has less weight due to mechanical design and it can be easily carried|
||Easily controllable|+|The instructions to the bot are given using bluetooth module and is made to work by using switch|
||Cost|0|The bot can be built using normal materials and is cost effective|
|2|Usage on different kinds of terrain|+|The bot can move on different terrains easily however it is less effective compared to the previous design|
||Good battery backup|+|The power supply to the bot is a 9V battery that gives high power supply|
||Compact and easy to carry|0|The bot has high centre weight and its legs are inclined thus it is not easy to carry|
||Easily controllable|+|There is a bluetooth module inside the bot which acts on the instructions recieved from the remote control|
||Cost|-|The components of the bot are costlier compared to the other design|
|3|Usage on different kinds of terrain|0|Datum|
||Good battery backup|0|Datum|
||Compact and easy to carry|0|Datum|
||Easily controllable|0|Datum|
||Cost|0|Datum|
|4|Usage on different kinds of terrain|+|The bots flat round limbs make it easy to walk on different terrains|
||Good battery backup|0|The battery backup of the design is of normal efficiency|
||Compact and easy to carry|--|The bot is relatively less compact and easier to carry|
||Easily controllable|0|The method to control the bot is by switch|
||Cost|-|The bot is pretty costly compared to the other design ideas|

Clustering of sub-systems:
![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/Sub-systems.png?raw=true)
![](https://github.com/e-division-2019-2020-odd/Repo-08/blob/master/sub-system.png?raw=true)

### INTERACTION DETAILS
Designed for locomotion on rough terrain and require control of leg actuators to maintain balance, sensors to determine foot placement and planning algorithms to determine the direction and speed of movement. The periodic contact of the legs of the robot with the ground is called the gait of the walker.

In order to maintain locomotion the center of gravity of the walker must be supported either statically or dynamically. Static support is provided by ensuring the center of gravity is within the support pattern formed by legs in contact with the ground. Dynamic support is provided by keeping the trajectory of the center of gravity located so that it can be repositioned by forces from one or more of its legs.

Quadrupedal or four-legged robots exhibit quadrupedal motion. They benefit from increased stability over bipedal robots, especially during movement. At slow speeds, a quadrupedal robot may move only one leg at a time, ensuring a stable tripod. Four-legged robots also benefit from a lower center of gravity than two-legged systems.

### SUB SYSTEM 1: DETECTION AND INDICATION OF OBSTACLES 
|types|Variation of Speed|Recording of walking patterns|
|---|---|---|
|Energy interaction|0|0|
|Data interaction|0|1|
|material interaction|0|0|
|spatial interaction|0|1|
### SUB SYSTEM 2:VARIATION OF SPEED
|TYPES|Detection and indication of obstacles|Recording of walking patterns|
|---|---|---|
|Energy interaction|0|0|
|Data interaction|0|1|
|material interaction|0|0|
|spatial interaction|0|1|
### SUB SYSTEM 3:Recording of walking patterns
|TYPES|Detection and indication of obstacles|Variation of speed|
|---|---|---|
|Energy interaction|0|0|
|Data interaction|1|1|
|material interaction|0|0|
|spatial interaction|1|1|