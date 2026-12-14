# 3: Building the Thermistor Circuit


In space, temperatures can fluctuate by hundreds of degrees. To prevent our spacecraft from freezing, we need a way to measure the temperature so we know when to turn our "heater" (the LED) on. 

We will do this using a **Thermistor**, a special type of resistor that changes its resistance based on how hot or cold it is. 

However, an Arduino cannot measure resistance directly; it can only measure *voltage*. To fix this, we will build a **Voltage Divider** by combining the thermistor with a resistor.

## Building the Circuit

Keep your LED wired exactly as it was in the previous step. Now, let's add the sensor:


1. Connect a wire from the 5V pin of arduino to the top of the + sign rail, next to J1.![STEP 1](STP0.jpeg)
2. Connect a wire from the hole of **+ sign rail, next to J11**, to J11.![STEP 1](STP1.jpeg)
3. Connect the thermister with one end on I11 and the other on H11.![STEP 2](STP2.jpeg)
4. Connect a wire from the Analog Pin 5,A5, to G11. **Right next to your Thermistor**.![step 3](STP3.jpeg)
5. Connect your other resistor with one end at F11 and the other at B11, in series with the rest of your components.![STEP 4](STP4.jpeg)
6. Connect a wire from A11 to the hole on the **- rail, right next to A11**. ![STEP 6](STP5.jpeg)

## Writing the Code

Instead of digital signals (`HIGH`/`LOW`), we will use **analog** signals to read a range of values from our sensor. 

Open your Arduino IDE and update your code. We are introducing `Serial.begin(9600)` so the Arduino can talk to your laptop, and `analogRead()` to measure the voltage. 


Copy the following code into your Arduino IDE.

```cpp
// 03: Reading the Thermistor

// Define our pins
int heaterLED = 2; 
int thermistorPin = A5; 

// A variable to store the temperature data
int thermistorValue = 0; 

void setup() {
  pinMode(heaterLED, OUTPUT);
  
  // Start the serial connection so the Arduino can send data to the laptop
  Serial.begin(9600); 
}

void loop() {
  // Read the analog voltage from the sensor (values range from 0 to 1023)
  thermistorValue = analogRead(thermistorPin); 

  // Print the value to the computer
  Serial.println(thermistorValue); 
  
  // A small delay to stop the data from scrolling too fast
  delay(100); 
}
```
Once again press the arrow to **upload** it to you Arduino. Clicking on this symbol in the top right should open open the **Serial Plotter**.

![alt text](image-3.png)

This plots the thermistor data sent from your Arduino on a graph. By pinching the thermistor with you fingers you should see the values change as the thermistor heats up. 
