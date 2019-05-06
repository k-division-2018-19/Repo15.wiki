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
 
 pinMode(3,OUTPUT);

  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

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


digitalWrite(3,HIGH);

digitalWrite(4,LOW);


digitalWrite(5,HIGH);

digitalWrite(6,LOW);



digitalWrite(7,HIGH);

digitalWrite(8,LOW);



delay(7000);

digitalWrite(3,LOW);

digitalWrite(4,HIGH);



digitalWrite(5,LOW);

digitalWrite(6,HIGH);



digitalWrite(7,LOW);

digitalWrite(8, HIGH);

delay(7000);


}

### Built Subsystem photos
![WhatsApp Image 2019-05-06 at 10 40 11 AM](https://user-images.githubusercontent.com/47136483/57210800-a6f41800-6ffb-11e9-96c7-038fc4dd15af.jpeg)
![WhatsApp Image 2019-05-06 at 11 02 44 AM](https://user-images.githubusercontent.com/47136483/57210808-b07d8000-6ffb-11e9-8e2e-e344c6bcc467.jpeg)

