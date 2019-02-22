## Problem Definition

"Design an affordable AC or DC powered game machine that reads inputs from the user.It must be compact roughly the size of 30 cm X 30 cm X 30 cm and weigh not more than 4 kg.It must be activated only when the user inputs tokens. It must be safe to use and must have a good user Interaction and provide 3 lives in a game-play lasting from 1 to 5 minutes. The game must be able to be controlled through sensors. It must keep track of High-score on that machine".

### List of Inputs and Outputs
contents|inputs|outputs
-|-|-
Energy|Electrical Energy|Sound energy,Light energy
Material|Token|Reward
Data|Information from sensor|Display of the game


###  Black Box Representation

![blackbox 2](https://user-images.githubusercontent.com/47136483/53002446-b7f8a880-3452-11e9-9746-3d04e08748a6.png)


### list of main functions

1.Accept tokens

2.Start the game

3.Run the game and timer.

4.Notify the end of time.

5.Display result and reward the player.


### Function tree

![function chart](https://user-images.githubusercontent.com/47136483/53002668-3bb29500-3453-11e9-95ee-e3b3a3a58b9d.png)

### Glass box representation

![glass box](https://user-images.githubusercontent.com/47136483/53217257-641dd780-367d-11e9-8d10-5eb8f0b21ca6.png)


### Concepts

Concept 1

![20190222_151747](https://user-images.githubusercontent.com/47136483/53234456-90554a80-36b5-11e9-832a-7983a7827442.jpg)

concept 2

![img-20190222-wa0009](https://user-images.githubusercontent.com/47136483/53233882-5df71d80-36b4-11e9-8bcc-03610060026a.jpg)

concept 3

![img-20190222-wa0008](https://user-images.githubusercontent.com/47136483/53233909-70715700-36b4-11e9-862f-9496a326f3ce.jpg)

concept 4

![img-20190222-wa0010](https://user-images.githubusercontent.com/47136483/53233817-43bd3f80-36b4-11e9-8a73-992d6e285217.jpg)




### Morphological chart

| |Function|mean1|mean2|mean3|
|-|-|-|-|-|
|1|Token Accepting and authentication|use of IR sensor| Use of Ultrasonic sensors | Activation by code
|2|Timer activation|LED indicators|LCD Display|Alarms and Buzzers
|3|Player time alerting| LED Indicators|Alarms and buzzers|LCD display 
|4|Result Display|LCD Display|-|-
|5|Rewarding the player|code to the shop owner|Dispensing directly from the machine|-|-