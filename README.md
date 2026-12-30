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


## 03. Potentiometer, LED Gauge, and kPa Conversion (Tinkercad Circuits)

![Potentiometer LED gauge](03-pot-led-gauge.png)

**Date:** 2026-12-22
**Tool:** Tinkercad Circuits (simulation)

### Circuit
- Potentiometer: left leg → 5V, middle leg → A0, right leg → GND
- Arduino pin 7 → 220Ω resistor → LED → GND
- Arduino pin 8 → 1kΩ resistor → LED → GND

The potentiometer stands in for a pressure sensor (MPX5010DP), which also outputs a voltage.

### Code
```cpp
void setup() {
  Serial.begin(9600);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop() {
  int value = analogRead(A0);
  float voltage = value * 5.0 / 1023.0;
  float kPa = (voltage / 5.0 - 0.04) / 0.09;
  Serial.println(kPa);

  if (value > 300) {
    digitalWrite(7, HIGH);
  } else {
    digitalWrite(7, LOW);
  }

  if (value > 700) {
    digitalWrite(8, HIGH);
  } else {
    digitalWrite(8, LOW);
  }

  delay(100);
}
```

### What I learned
- `analogRead(A0)` reads 0V to 5V as a number from 0 to 1023.
- `if / else`: turn the LED on above a threshold, otherwise turn it off.
  - 0 to 300: no LEDs, 301 to 700: pin 7 only, 701 to 1023: both LEDs
  - My first version used a range (`value > 300 && value <= 700`), so pin 7 turned off above 700. A gauge only needs `value > 300`.
- "Less than or equal" is `<=`, not `<==`. Only one equal sign, not two
- A variable must be declared/defined before it is used. Printing `voltage` above the line that creates it gave "was not declared in this scope". -> I kind of struggled in here.
- `int` holds whole numbers, `float` holds decimals.
- The program is: read → convert → show. Number → voltage → kPa.
  - Knob at the two ends: -0.44 kPa (0V) and 10.67 kPa (5V)

### Next
- Rebuild on a breadboard with the real kit
- Replace the potentiometer with the real pressure sensor


## 04. LED Blink on a Real Breadboard (Arduino UNO)

![LED blinking on a breadboard](04-breadboard-led.gif)

**Date:** 2026-12-28
**Tool:** Real Arduino UNO, breadboard, Arduino IDE

### Circuit
Arduino pin 7 → 220Ω resistor → LED (+, long leg) → LED (−, short leg) → GND

Same circuit as 01, but built by hand with real parts.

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
- On a breadboard, the 5 holes A to E with the same number are connected inside. Parts in the same numbered line are joined, like with a wire.
- My LED did not turn on at first. I had two mistakes:
  - I used a 10kΩ resistor (brown, black, orange, gold) instead of 220Ω (red, red, brown, gold). Too much resistance makes the LED very dim.
  - One resistor leg was one line off, in the same line as GND. The current skipped the LED and went straight to GND.
- To upload to a real board: select the board and port, then press the → (Upload) button.
- The code stays on the board, so it runs again when I plug the USB back in.
- Unplug the USB before moving parts.

### Next
- Rebuild the LED gauge with the real potentiometer
- Replace the potentiometer with the real pressure sensor


## 05. LED Gauge with a Real Potentiometer (Arduino UNO)

![LED gauge with both LEDs on](05-led-gauge.jpg)

Turning the knob switches the pin 7 LED (recorded before I added the second LED):

![Turning the potentiometer](05-knob.gif)

**Date:** 2026-12-31
**Tool:** Real Arduino UNO, breadboard, Arduino IDE

### Circuit
- Potentiometer: one outer leg → 5V, middle leg → A0, other outer leg → GND
- Arduino pin 7 → 220Ω resistor → red LED → GND
- Arduino pin 8 → 220Ω resistor → blue LED → GND

Same idea as 03, but built by hand with real parts.

### Code
```cpp
void setup() {
  Serial.begin(9600);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop() {
  int value = analogRead(A0);
  Serial.println(value);

  if (value > 300) {
    digitalWrite(7, HIGH);
  } else {
    digitalWrite(7, LOW);
  }

  if (value > 700) {
    digitalWrite(8, HIGH);
  } else {
    digitalWrite(8, LOW);
  }

  delay(100);
}
```

### What I learned
- `value` is a box that holds the knob reading (0 to 1023). The `if` checks that box to decide which LEDs turn on.
  - 0 to 300: no LEDs, 301 to 700: pin 7 only, 701 to 1023: both LEDs
- With nothing connected to A0, the reading is random, so the LED can flicker. Connecting the potentiometer fixes it.
- `Serial.begin(9600)` starts the connection to the computer, and `Serial.println(value)` sends the number so I can see it.
- The two outer legs of the potentiometer can be swapped. Only the turning direction changes. The middle leg must go to A0.

### Next
- Replace the potentiometer with the real pressure sensor (MPX5010DP)
