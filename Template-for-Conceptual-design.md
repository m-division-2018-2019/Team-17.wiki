# **Template for Conceptual design**

**Task 2.1:** Formulate the problem definition by listing objectives, constraints and functions.


***

**Problem definition:** To design a bot controlled remotely by gestures which can pick and place blocks one on top of another to build a tower. It should be stable enough and respond as quickly as possible.The bot should be 1ft*1ft in length and breadth and height 1-3ft approximately. It should weigh less than 5 kg and should able to pick and place 3-4 objects of 20-25 grams in one minute. It should be able to sense the gestures made by the user upto a range of atleast 1-2 meters. It should cost approximately 4000/- to 6000/- rupees. It should be ready by 25th April,2019. The user should able to operate it by making hand gestures and should work like a crane. It should give an indication when there is no object around and should sense if there's any obstacle around. The bot should be able to record a gesture made by the user once and then run it repeatedly without the user having to make the same gesture again. The bot should provide the user with the function of controlling the size of the clamp such that he can stop the contraction and expansion of the clamp. It should play victory music and blinking LEDs


***

**Task 2.2:** List the inputs, outputs of the system and represent black box model.

|Inputs|Outputs|
|------|-------|
|1. Cubes |1. Cubes placed one on top of other to build a tower. |
|2. Power|2. |
|3. Gesture|3. Movement of the bot|







**Task 2.3:** List the functions of the system: 

1. Pick and place blocks one on top of another to build a tower.

Sub-functions: Open the clamp--->Hold the object---> Pick it and place it.


2. User should be able to control it remotely.

Sub-functions: The user should make gesture---> The bot receives the signal---> The bot makes the movement.

3.The bot should provide the user with the function of controlling the size of the clamp such that he can stop the contraction and expansion of the clamp.

Sub-functions: Take input from user on whether he want to open or close the clamp---> Use gear mechanism to open or close the clamp.

4. It should give an indication to the user that he has won the game.

Sub-functions: 

a) Verify whether all the boxes are placed one on top of other.

b) Notify the user that he has won the game.

                 



2.3.2 Write the glass box representation of the system in terms of functional blocks (requirements in the system with respect to user actions)

**Task 2.4:** Complete the morphological charts by exploring the alternative means of achieving the functions.

|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|------|------|------|------|
|Pick and Place|Using clamp|Using Vacuum|Using Magnet|Using hook|
|Remote Operation|Using Phone|Using Glove|Using PC|Using Remote|
|Open and Close Clamp|||||
|End game notification|Music|Voice notification|Text Notification|Blinking LEDs|
