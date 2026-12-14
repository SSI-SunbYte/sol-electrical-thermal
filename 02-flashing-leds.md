# 2: Flashing heater LED

In the SunbYte project, we use resistive heaters to keep spacecraft components from freezing in the extreme cold of near-space. For this workshop, we will use a **Red LED** to represent our heater. When the LED is on, the "heater" is active!

Here is the list of components you need, if you feel anything is missing, go ahead scream at the top of your lungs and someone should help you:
* Arduino Uno
* Breadboard
* USB cable
* 1x Red LED
* 1x Resistor
* Jumper wires

## Building the Circuit
Just keep following the images that you see below and read the instructions with them and you can flex doing this entire workshop without anybody's help and fake being great at electronics: 
1. Connect the resistor one end on I4 and the other on E4.![STEP 1](STP01.jpeg)
2. Connect the longer leg of the LED to D4, and the shorter one to C5.![STEP 2](STP02.jpeg)
3. Connect a wire from the digital Pin 2, to J4. Right next to your Resistor.![step 3](STP03.jpeg)
4. Connect a wire from B5 to the - blue rail hole **right next** to A5.![STEP 4](STP04.jpeg)
5. Connect the GND pin of the arduino to the first hole after the - sign, right next to a1. ![STEP 6](STP05.jpeg)

*(Refer to the diagram below to check your wiring)*  


## Writing the Code

Open the **Arduino IDE** on your laptop. Click **File** in the top left, then **New Sketch**.
 
Every Arduino program has two main parts:
* `setup()`: Runs exactly once when the Arduino turns on. We use this to configure our pins.
* `loop()`: Runs continuously forever. We use this to turn the LED on and off.

Copy the following code into your Arduino IDE. 

```cpp
// 02: Flashing the Heater LED

// Let's tell the Arduino which pin our LED is connected to! In this case pin 2. 
int heaterLED = 2; 

void setup() {
  // We need to tell the Arduino that our LED pin will send power OUT, pinMode allows us to do that. 
  pinMode(heaterLED,OUTPUT ); 
}

void loop() {
  // 1. Turn the LED ON. 
  // In Arduino, 'HIGH' means sending power (turning it on).
  digitalWrite(heaterLED, HIGH); 
  
  // 2. Keep it on for 1 second.
  // The delay() function uses milliseconds. (1000 milliseconds = 1 second).
  delay(1000); 
  
  // 3. Turn the LED OFF.
  // In Arduino, 'LOW' means stopping the power.
  digitalWrite(heaterLED, LOW); 
  
  // 4. Wait for another second while it is off before the loop repeats.
  delay(1000); 
}
```
Click the arrow pointing right. This is how you upload your code to the Arduino.


![alt text](image-1.png)

You LED should be flashing on then off every second, representing the heater turning on and off. 
