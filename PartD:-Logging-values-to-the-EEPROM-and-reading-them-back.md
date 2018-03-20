## 1. Design your logger
We used a photocell as our sensor.

#### a. Turn in a copy of your final state diagram
<img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/diagram.png" width="600" height="500">

## 2. Reading and writing values to the Arduino EEPROM

#### a. How many byte-sized data samples can you store on the Atmega328?
1024 byte-sized data samples.

#### b. How would you get your analog data from the ADC to be byte-sized?
- Reduce the resolution of the data from 0 - 1023 to 0 - 255. <br />
Divide the data by 4 -> (1023 / 4) = ~255
- Allocate more bytes for the analog data e.g. 4 bytes to a 10-bit analog data

## 3. Reading and writing values to the Raspberry Pi 
N/A

## 4. Create your data logger! 

<img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/Data_Logger.jpg" width="325" height="225"><br /><br />
Link to our [VIDEO](https://drive.google.com/file/d/1-8cJG2_d1un3mLvvaLjpAbwuNeVXOuCH/view?usp=sharing)

**Code** <br />
Write to EEPROM<br />

```
/* Photocell simple testing sketch.  
  
Connect one end of the photocell to 5V, the other end to Analog 0. 
Then connect one end of a 10K resistor from Analog 0 to ground  
Connect LED from pin 11 through a resistor to ground  
For more information see http://learn.adafruit.com/photocells */ 

#include "pitches.h"
#include <EEPROM.h> 

int addr = 0; 

int photocellPin = A0;     // the cell and 10K pulldown are connected to a0 
int photocellReading;     // the analog reading from the sensor divider 
int val;

void setup(void) { 
  // We'll send debugging information via the Serial monitor 
  Serial.begin(9600);    
} 
  
void loop(void) { 
  photocellReading = analogRead(photocellPin);   
//  
  Serial.print("address = ");
  Serial.println(addr);
  Serial.print("Analog reading = "); 
  Serial.println(photocellReading);     // the raw analog reading 
  
  val = photocellReading/4; 
  EEPROM.write(addr, val); 
  addr = addr + 1; 
   
  if (addr == EEPROM.length()) { 
    addr = 0; 
  } 
  Serial.print("recorded value on EEPROM = "); 
  Serial.println(val);     // the converted analog reading 
  delay(1000);  
}
```
<br />
Read from EEPROM<br />

```
/* Photocell simple testing sketch.  
  
Connect one end of the photocell to 5V, the other end to Analog 0. 
Then connect one end of a 10K resistor from Analog 0 to ground  
Connect LED from pin 11 through a resistor to ground  
For more information see http://learn.adafruit.com/photocells */ 

#include "pitches.h"
#include <EEPROM.h> 

int addr = 0; 

int photocellReading;     // the analog reading from the sensor divider 
int LEDpin1 = 3;            // connect Red LED to pin 11 (PWM pin) 
int LEDpin2 = 5; 
int LEDpin3 = 4; 
int LEDbrightness;        
int value = 0; 

int noteDuration = 1000 / 8;

void setup(void) { 
  // We'll send debugging information via the Serial monitor 
  Serial.begin(9600); 
} 
  
void loop(void) {   
  addr = 0;
  for (int i = 0; i < 20; i ++ ){
    value = EEPROM.read(addr); 
    photocellReading = value; 
    
    Serial.print("address = ");
    Serial.println(addr);
    Serial.print("value = "); 
    Serial.println(value);
     
    if(photocellReading < 100){ 
      LEDbrightness = 255;
      tone(8, NOTE_G3, noteDuration); 
    } 
    else{ 
      LEDbrightness = 0; 
    } 

    analogWrite(LEDpin1, LEDbrightness); 
    analogWrite(LEDpin2, LEDbrightness); 
    analogWrite(LEDpin3, LEDbrightness); 
  
    addr = addr + 1; 
    delay(1000);  
  }
}
```
<br />
Clear data stored in EEPROM<br />

```
/*
 * EEPROM Clear
 *
 * Sets all of the bytes of the EEPROM to 0.
 * Please see eeprom_iteration for a more in depth
 * look at how to traverse the EEPROM.
 *
 * This example code is in the public domain.
 */

#include <EEPROM.h>

void setup() {
  // initialize the LED pin as an output.
  pinMode(5, OUTPUT);
  
  /***
    Iterate through each byte of the EEPROM storage.

    Larger AVR processors have larger EEPROM sizes, E.g:
    - Arduno Duemilanove: 512b EEPROM storage.
    - Arduino Uno:        1kb EEPROM storage.
    - Arduino Mega:       4kb EEPROM storage.

    Rather than hard-coding the length, you should use the pre-provided length function.
    This will make your code portable to all AVR processors.
  ***/

  for (int i = 0 ; i < EEPROM.length() ; i++) {
    EEPROM.write(i, 0);
  }

  // turn the LED on when we're done
  digitalWrite(5, HIGH);
}

void loop() {
  /** Empty loop. **/
}
```