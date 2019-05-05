## Subsystem name: GamePlay

## Fabrication plan
At first we built he housing box of the dc motors with plywood. We fixed the dc motors to the top of the box using clamps, bolts and nuts. We made the belt-drive with an elastic belt. We joined the belt using cyanoacrylate adhesive and did not go for sewing as it would take more time and become complex for us.We made a seat for the targets and the limit switches and joined them to the belt. We cut out the targets from a 5 mm thick foam sheet and stuck them to the seat made earlier. In the end we fabricated the housing using sticker paper.   

## Interaction Aspect details
The player has to hit he moving targets either with a gun or with a ball.

## Program to run the subsystem

void setup() {
  
// put your setup code here, to run once:

  pinMode(9,INPUT);

  pinMode(10,INPUT);

  pinMode(11,INPUT);

  Serial.begin(9600);

}



void loop() {

  // put your main code here, to run repeatedly:

if(digitalRead(9)==HIGH)

{

  score=score+1;



  delay(500);

}

if(digitalRead(10)==HIGH)

{

  score=score+2;

  delay(500);

}

if(digitalRead(11)==HIGH)

{

  score=score+3;

  delay(500);

}


