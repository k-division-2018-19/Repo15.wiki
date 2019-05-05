## Name: Game-Boot
## Fabrication plan

 We have planned to make the model using foam sheet as foam sheet is very easy to cut and it is also strong enough.
we cut holes in the box made by foam sheet for coin insert slot and for the LCD display. We have kept the Arduino mega 2560 inside the box. we have attached the ir sensor behind the coin slot. since the foam sheet was white and the ir sensor was detecting it, we used black insulation tape that blocks the ir radiation.

## Interaction aspect details

### Material Interaction:

Coin inserted into the slot is sensed by the ir sensor
### Data Interaction:
The information that the coin has been sensed is passed on to the next subsystem
### Energy interaction
5V supply is needed to power the Arduino

### Program to run the subsystem

void setup() {
 
 // put your setup code here, to run once:

pinMode(2,INPUT);

Serial.begin(9600);

}

void loop() {
  
// put your main code here, to run repeatedly:

int ir;

ir=digitalRead(2);

Serial.println(ir);

} 