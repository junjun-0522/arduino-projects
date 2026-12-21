# arduino-projects
## 01. LED Blink (Tinkercad Circuits)

![LED blink](01-led-blink.png)

**Date:** 2026-12-20
**Tool:** Tinkercad Circuits (simulation)

### Circuit
Arduino pin 7 → 220Ω resistor → LED (+, bent leg) → LED (−, straight leg) → GND

The resistor limits current so the LED doesn't burn out.

### Code
```cpp
void setup() {
  pinMode(7, OUTPUT);
}

void loop() {
  digitalWrite(7, HIGH);
  delay(100);
  digitalWrite(7, LOW);
  delay(900);
}
```

### What I learned
- `loop()` repeats forever. One cycle = sum of the delays.
- `delay()` sets how long the previous state (on or off) is held.
  - 1000 / 1000: slow, even blink [2-second(1000ms+1000ms) cycle]
  - 100 / 900: short flash once per second
  - 900 / 100: mostly on, with a short off blink
- Moving the LED from pin 8 to pin 7 meant changing the PIN in
  three places in the code. Have to check all three to make sure it works

### Next
- Rebuild the same circuit on a breadboard
- Blink two LEDs alternately

## 02. Two LEDs Blinking Alternately (Tinkercad Circuits)

![Two LEDs alternate](02-two-led-alternate.png)

**Date:** 2026-12-21
**Tool:** Tinkercad Circuits (simulation)

### Circuit
- Arduino pin 7 → 220Ω resistor → LED (+, bent leg) → LED (−, straight leg) → GND
- Arduino pin 8 → 1kΩ resistor → LED (+, bent leg) → LED (−, straight leg) → GND
- Both LEDs share the same GND pin.

### Code
```cpp
void setup() {
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop() {
  digitalWrite(7, HIGH);
  digitalWrite(8, LOW);
  delay(200);
  digitalWrite(7, LOW);
  digitalWrite(8, HIGH);
  delay(800);
}
```

### What I learned
- `HIGH` = the pin outputs 5V, so current flows and the LED turns on. `LOW` = 0V, no current, LED turns off.
- Arduino code is case-sensitive. `Low` / `High` gave a "was not declared in this scope" error. It must be `LOW` / `HIGH`. "must capitailze"
- In an error like `8:19`, 8 is the line number and 19 is the character position.
- One `delay()` holds the state of all pins at once.
  - 200 / 800: pin 7 LED is on for 200ms, then pin 8 LED is on for 800ms. One cycle = 1000ms.
- Smaller resistor → more current → brighter LED. The pin 7 LED (220Ω) was brighter than the pin 8 LED (1kΩ).
- Read resistor color bands with the gold/silver band on the right. Reading from the wrong end gives the wrong value.

### Next
- Rebuild on a breadboard with the real kit
