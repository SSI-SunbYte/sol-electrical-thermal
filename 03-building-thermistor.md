# 3: Building the Thermistor Circuit


In space, temperatures can fluctuate by hundreds of degrees. To prevent our spacecraft from freezing, we need a way to measure the temperature so we know when to turn our "heater" (the LED) on. 

We will do this using a **Thermistor**, a special type of resistor that changes its resistance based on how hot or cold it is. 

However, an Arduino cannot measure resistance directly; it can only measure *voltage*. To fix this, we will build a **Voltage Divider** by combining the thermistor with a resistor.

## Building the Circuit

Keep your LED wired exactly as it was in the previous step. Now, let's add the thermistor circuit: 

- Add the thermistor and 10K Ohm resistor to the breadboard as shown in the picture (the resistor has brown stripe on both ends). 
- Jumper wires should be used to connected one of the thermistor legs to 5V
- Use another jumper wire to connect between the thermistor and resistor to pin A5 on the Arduino.
<img src="image-11.png" alt="alt text" width="60%" />

## Writing the Code

Instead of digital signals (`HIGH`/`LOW`), we will use **analog** signals to read a range of values from our sensor. 

Open your Arduino IDE and update your code. We are introducing `Serial.begin(9600)` so the Arduino can talk to your laptop, and `analogRead()` to measure the voltage on the thermistor pin (A5). 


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
Once again press the arrow to **upload** it to you Arduino. Clicking on this symbol in the top right should open open the **Serial Monitor:**

![alt text](image-4.png)

You should now see a live feed of the values from the thermistor.
