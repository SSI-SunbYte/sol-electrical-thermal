# 2: Flashing heater LED

In the SunbYte project, we use resistive heaters to keep spacecraft components from freezing in the extreme cold of near-space. For this workshop, we will use a **Red LED** to represent our heater. When the LED is on, the "heater" is active!

Here is the list of components you need. Hopefully you should have everything in the bag you are given. Let us know if not:
- Arduino Uno
- Breadboard
- USB cable
- 1x Red LED
- 1x 220 Ohm Resistor
- Jumper wires

## Building the Circuit
When building on the circuit make sure the USB is disconnected from the Arduino.


1. First use the jumper cables to connect the Arduino's 5V and GND to the 5V and GND rails on the  breadboard.
<img src="image-6.png" alt="alt text" width="60%" />
2. Add the LED and the 220 Ohm resistor to the breadboard (The resistor has 2 red stripes at one end). The LED's positive legs should be connected to  Pin 2 on the Arduino using jumper wire. <img src="image-10.png" alt="alt text" width="60%" />

> [!WARNING]  
> Make sure positive leg of the  LED is the one connected to the Arduino's pins. Connecting it the wrong way may cause the LED to break.  
> <img src="image-8.png" alt="alt text" width="20%" />

## Writing the Code

Open the **Arduino IDE** on your laptop. Click **File** in the top left, then **New Sketch**.
 
Every Arduino program has two main parts:
- `setup()`: Runs exactly once when the Arduino turns on. We use this to configure our pins.
- `loop()`: Runs continuously forever. We use this to turn the LED on and off.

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
