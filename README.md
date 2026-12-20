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
