# Hit the Target
## Photograph
![WhatsApp Image 2019-05-03 at 2 07 38 PM](https://user-images.githubusercontent.com/47136483/57197495-930dcf00-6f85-11e9-829c-d01082801378.jpeg)

## Circuit diagram
![Screenshot (93)](https://user-images.githubusercontent.com/47136483/57198702-75dffd00-6f93-11e9-9e19-013c8bedceba.png)


## Bill of materials
![Screenshot (34)](https://user-images.githubusercontent.com/47136483/57197282-10841000-6f83-11e9-9e70-c08baeb66a0c.png)

## Flowchart
![Screenshot (38)](https://user-images.githubusercontent.com/47136483/57197398-66a58300-6f84-11e9-8ac9-3a199e59d74c.png)

## code


#include<LiquidCrystal.h>

const int rs = 31, en = 33, d4 = 51, d5 = 49, d6 = 47, d7 = 45;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int score=0,switch1,switch2,switch3;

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

  pinMode(2,INPUT);

  Serial.begin(9600);

  lcd.begin(16,2);

}

void counter(){

  long long int time_ref=millis();

  while(millis()-time_ref<7000)
  {


          if(digitalRead(9)==HIGH)

      {

        score=score+1;

      

        delay(1000);

      }

      if(digitalRead(10)==HIGH)

      {

        score=score+2;

        delay(1000);

      }

      if(digitalRead(11)==HIGH)

      {

        score=score+3;

        delay(1000);

      }

      Serial.println(score);

      lcd.setCursor(0,1);

      lcd.print(score);

      }

  }

  
void boot() {

  // put your main code here, to run repeatedly:

//counter();


//Serial.println(score);

lcd.clear();

digitalWrite(3,HIGH);

digitalWrite(4,LOW);



digitalWrite(5,HIGH);

digitalWrite(6,LOW);



digitalWrite(7,HIGH);

digitalWrite(8,LOW);

counter();

//delay(7000);

digitalWrite(3,LOW);

digitalWrite(4,HIGH);



digitalWrite(5,LOW);

digitalWrite(6,HIGH);



digitalWrite(7,LOW);

digitalWrite(8, HIGH);

//delay(7000);

counter();

}
void loop(){
  Serial.println(digitalRead(2));

  lcd.setCursor(0,0);

  lcd.clear();


  lcd.print("Insert coin&enjoy");

  if(digitalRead(2)==LOW){

      boot();

  }

}




