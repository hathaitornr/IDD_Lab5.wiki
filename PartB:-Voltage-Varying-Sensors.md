## 1. IR Distance Sensor

<img align="left" src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/Distance_Sensor1.jpg" width="300" height="225"><img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/Distance_Sensor2.jpg" width="350" height="225">

**Code**
```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

//Fading with Potentiometer
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Analog value is:");
  
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // turn the ledPin on
  analogWrite(ledPin, sensorValue / 4);
  lcd.setCursor(0, 1);
  lcd.print(analogRead(A0));
  delay(1000);
}
```
#### a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?

<img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/B1a.jpg" width="300" height="300">

The distance reading went up to about 708 -> 708 * (5.0 / 1023.0) -> 3.4V <br />
It almost matches up with the readings from [the datasheet](https://www.sparkfun.com/datasheets/Components/GP2Y0A21YK.pdf).

## 2. Accelerometer
<img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/Accelerometer.jpg" width="300" height="225">

**Code**
```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// these constants describe the pins. They won't change:
const int groundpin = 12;             // analog input pin 4 -- ground
const int powerpin = 14;              // analog input pin 5 -- voltage
const int xpin = A0;                  // x-axis of the accelerometer
const int ypin = A1;                  // y-axis
const int zpin = A2;                  // z-axis (only on 3-axis models)

void setup() {

  // initialize the serial communications:
  Serial.begin(9600);
  
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);

  // Provide ground and power by using the analog inputs as normal digital pins.
  // This makes it possible to directly connect the breakout board to the
  // Arduino. If you use the normal 5V and GND pins on the Arduino,
  // you can remove these lines.
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);
}

void loop() {
  // print the sensor values on LCD:
  lcd.setCursor(0, 0);
  lcd.print(analogRead(xpin));
  lcd.setCursor(4, 0);
  lcd.print(',');
  lcd.setCursor(6, 0);
  lcd.print(analogRead(ypin));
  lcd.setCursor(10, 0);
  lcd.print(',');
  lcd.setCursor(12, 0);
  lcd.print(analogRead(zpin));

  // print the sensor values:
  Serial.print(analogRead(xpin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(ypin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(zpin));
  Serial.println();
  // delay before next reading:
  delay(1000);
}
```
#### a. Include your accelerometer read-out code in your write-up.
Code as shown above. <br /><br />
**Read-out** <br />
<img src="https://github.com/hathaitornr/IDD_Lab5/blob/master/pics/B2.png" width="200" height="300">