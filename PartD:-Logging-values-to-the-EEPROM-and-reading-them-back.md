## 1. Design your logger
We used a photocell as our sensor.

#### a. Turn in a copy of your final state diagram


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