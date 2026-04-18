# ESP32-gpio-led-blink
Basic GPIO output project using ESP32 to blink an LED with a fixed time interval. Demonstrates digital output control and pin configuration.
# ESP32 GPIO LED Blink

This is one of my first experiments with the ESP32, where I implemented a simple LED blinking program using a GPIO pin.

The goal of this project was to understand how to configure a pin as an output and control it using code.

##  Hardware Used

* ESP32 Development Board
* LED
* Resistor (220Ω recommended)
* Connecting wires

##  Working

The LED connected to GPIO 26 turns ON and OFF every 500 milliseconds.
This creates a continuous blinking effect.

##  What I Learned

* How to configure GPIO pins using `pinMode`
* Controlling digital output using `digitalWrite`
* Basic timing using `delay()`

##  Circuit

* LED connected to GPIO 26
* GND connected properly

## Code

```cpp
void setup() {
  pinMode(26, OUTPUT);
}

void loop() {
  digitalWrite(26, HIGH);
  delay(500);
  digitalWrite(26, LOW);
  delay(500);
}
```

##  Future Improvements

* Replace delay with timer-based control
* Add push button input
* Implement PWM for LED fading
