## Subsystem name: Scoring
## Fabrication Plan: 
We had to solder the LCD pins to the LCD panel. we then fit the LCD panel to the GameBoot body. We set the contrast to the highest level using a 10k Potentiometer.
## Interaction aspect details
The score counted in the previous subsystem had to be displayed in the 16x2 LCD display
## Program

#include<LiquidCrystal.h>

const int rs = 31, en = 33, d4 = 51, d5 = 49, d6 = 47, d7 = 45;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int score=0,

void setup() {

  // put your setup code here, to run once:

  Serial.begin(9600);

  lcd.begin(16,2);

}



void loop() {

  // put your main code here, to run repeatedly:


lcd.setCursor(0,1);

lcd.print(score);

}


