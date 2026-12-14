# 4: Controlling Temperature

Now that our Arduino is reading the thermistor, it's time to create our telemetry dashboard! In mission control, engineers don't just look at scrolling numbers; they look at graphs to see how systems behave over time.

We are going to use the **Serial Plotter** to graph our temperature data against a target temperature, creating a visual dashboard just like the one you see here:

![Telemetry Dashboard](image_d2e886.png.png)

## Writing the Thermostat Code

We are going to combine our LED code and our Thermistor code into one final program. We will also add a simple `if/else` statement. This will act as our spacecraft's thermostat: if the temperature drops below our target, turn the heater (LED) on. If it's above the target, turn it off.

We want the Arduino IDE draw two separate lines on the graph (one for the "Target" and one for the "Thermistor"), we have to format our `Serial.print` statements in a very specific way with commas and labels.

Copy the following code into your Arduino IDE.

```cpp
// 04: The Complete Thermal Management System

int heaterLED = 2; 
int thermistorPin = A5; 

// Target threshold (must be between 0 and 1023 for analogRead)
// Adjust this to sit just above or below your room-temperature reading
int targetValue = 500; 

void setup() {
  pinMode(heaterLED, OUTPUT);
  Serial.begin(9600); 
}

void loop() {
  int thermistorValue = analogRead(thermistorPin);

  // --- TELEMETRY OUTPUT FOR THE SERIAL PLOTTER ---
  // Clean format without extra spaces so Arduino IDE 2.x labels both lines
  Serial.print("Target:");
  Serial.print(targetValue);
  Serial.print(",");
  Serial.print("Thermistor:");
  Serial.println(thermistorValue);

  // --- THERMOSTAT LOGIC ---
  if (thermistorValue < targetValue) {
    digitalWrite(heaterLED, HIGH); 
  } else {
    digitalWrite(heaterLED, LOW); 
  }
  
  delay(100); 
}
```
Once again press the arrow to **upload** it to you Arduino. Clicking on this symbol in the top right should open open the **Serial Plotter:**

![alt text](image-5.png)

After you do this the Arduino will start to plot the data from the thermistor. As you pinch the thermistor, the temperature will increase and the LED will stay on until the temperature reaches the threshold value.

When the LEDs turns off (simulated heater off) release you fingers. As the thermistor cools down below the threshold the LED will turn on again starting the cycle again.