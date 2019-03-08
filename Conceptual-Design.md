## Problem Definition

"Design an portable,entertaining AC or DC powered game machine that reads inputs from the user.It must be compact roughly the size of 45 cm X 45 cm X 45 cm and weigh not more than 4 kg.It must be activated only when the user inputs tokens. It must be safe to use and must have a good user Interaction in a game-play lasting from 3 minutes. The game must be able to be controlled through sensors. It must keep track of High-score on that machine".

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
![20190307_220618](https://user-images.githubusercontent.com/47136483/54005145-4e7cd780-417e-11e9-8c85-a28ae5a4ee00.jpg)



concept 2
![img_20190308_083123](https://user-images.githubusercontent.com/47136483/54005165-6c4a3c80-417e-11e9-89eb-de31253a483d.jpg)


concept 3
![img-20190308-wa0000](https://user-images.githubusercontent.com/47136483/54005311-f1cdec80-417e-11e9-8e37-32321a5ebdd8.jpg)

concept 4
![img-20190308-wa0003](https://user-images.githubusercontent.com/47136483/54005334-04e0bc80-417f-11e9-8b06-e94dc2725718.jpg)




### Morphological chart

| |Function|Mean1|Mean2|Mean3|
|-|-|-|-|-|
|1|Token Accepting and authentication|use of IR sensor| Use of Ultrasonic sensors |-
|2|Timer and game activation|Buttons|Touch sensors|Alarms and Buzzers
|3|Player time alerting| LED Indicators|Alarms and buzzers|LED display 
|4|Result Display|LCD Display|Seven segment display|LED Display
|5|Rewarding the player|code to the shop owner|Dispensing directly from the machine|-|-