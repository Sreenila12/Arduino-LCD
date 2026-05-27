# Day 3 — Arduino LCD Display with Counter & Button (Wokwi)

A beginner-friendly Arduino project simulated on [Wokwi](https://wokwi.com) that displays a live counter on a 16x2 LCD screen and resets it with a push button. 
Built as part of a daily Arduino learning challenge.

---

## What It Does

- Shows a **welcome message** on boot for 2 seconds
- **Counts up every second** on the top row of the LCD
- Pressing the **button resets** the counter to 0 and shows "Reset!" on the bottom row
- Uses **non-blocking timing** with `millis()` so the button always stays responsive

---

## Components

| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| 16x2 LCD with I2C backpack | 1 |
| Push button | 1 |
| Jumper wires | 6 |

---

## Wiring

### LCD (I2C module) → Arduino Uno

| LCD Pin | Arduino Pin | Description |
|---|---|---|
| VCC | 5V | Power |
| GND | GND | Ground |
| SDA | A4 | I2C data |
| SCL | A5 | I2C clock |

### Button → Arduino Uno

| Button Leg | Arduino Pin | Description |
|---|---|---|
| Leg 1 | Pin 2 | Signal |
| Leg 2 | GND | Ground |

> No external resistor needed — the code uses `INPUT_PULLUP` which activates the Arduino's built-in 20kΩ pull-up resistor.

---

## Library Required

Install **LiquidCrystal I2C** from the Wokwi Library Manager (or Arduino IDE Library Manager) before running.

Search for: `LiquidCrystal I2C` by Frank de Brabander

---

## Code

```cpp
// Day 3 — LCD Display with Counter + Button
// Library: LiquidCrystal I2C

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// I2C address 0x27, 16 columns, 2 rows
LiquidCrystal_I2C lcd(0x27, 16, 2);

const int BUTTON_PIN = 2;
int counter = 0;
bool buttonPressed = false;
unsigned long lastUpdate = 0;

void setup() {
  lcd.init();
  lcd.backlight();
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  // Welcome screen
  lcd.setCursor(0, 0);
  lcd.print("  Hello World!  ");
  lcd.setCursor(0, 1);
  lcd.print(" Arduino + LCD  ");
  delay(2000);
  lcd.clear();
}

void loop() {
  // Update counter every second
  if (millis() - lastUpdate >= 1000) {
    lastUpdate = millis();
    counter++;

    lcd.setCursor(0, 0);
    lcd.print("Count: ");
    lcd.print(counter);
    lcd.print("       "); // clear old digits
  }

  // Check button (LOW = pressed, INPUT_PULLUP)
  if (digitalRead(BUTTON_PIN) == LOW) {
    if (!buttonPressed) {
      buttonPressed = true;
      counter = 0;             // reset counter
      lcd.setCursor(0, 1);
      lcd.print("Reset!          ");
    }
  } else {
    if (buttonPressed) {
      buttonPressed = false;
      lcd.setCursor(0, 1);
      lcd.print("Btn: press me! ");
    }
  }
}
```

---

## How It Works

### Libraries
`Wire.h` is Arduino's built-in I2C library that handles all low-level signaling on the SDA and SCL lines. 
`LiquidCrystal_I2C.h` sits on top of it and provides friendly functions like `lcd.print()` and `lcd.setCursor()` instead of raw byte commands.

### Non-blocking timing with millis()
Instead of `delay(1000)` which freezes the entire Arduino, this project uses `millis() - lastUpdate >= 1000`. 
The `millis()` function returns how many milliseconds have passed since boot. Subtracting the last saved timestamp tells us elapsed time — when it hits 1000ms 
we act, then save the new timestamp. The loop keeps running freely the rest of the time, so the button always responds instantly.

### Button edge detection
The `buttonPressed` flag detects the exact moment the button transitions from not-pressed to pressed. Without it, the reset code would fire thousands of times per second while the button is held. The `else` block catches the release in the same way — each press and each release triggers exactly one action.

### INPUT_PULLUP
Using `pinMode(BUTTON_PIN, INPUT_PULLUP)` enables the Arduino's internal 20kΩ resistor connected to 5V.
The pin reads HIGH by default. Pressing the button connects it to GND, pulling it LOW. This is why the code checks for `== LOW` to detect a press.

### I2C and the LCD backpack
The I2C bus uses only two wires — SCL (clock) and SDA (data). The Arduino sends the LCD's address (`0x27`) first so the module knows the message is for it.
The small PCB backpack soldered onto the LCD translates the 2-wire I2C signal into the 8+ parallel signals the LCD chip needs internally. 
It also has a blue potentiometer to adjust display contrast.

---

## Simulate on Wokwi

1. Go to [wokwi.com](https://wokwi.com) → New Project → **Arduino Uno**
2. Click **+** → search **LCD1602 I2C** → add to canvas
3. Add a **Push Button** from the components panel
4. Wire as per the table above
5. Open **Library Manager** → search **LiquidCrystal I2C** → install
6. Paste the code into `sketch.ino`
7. Click **▶ Start Simulation**

---

## Key Concepts Covered

- I2C communication protocol (SDA / SCL)
- `LiquidCrystal_I2C` library — `init()`, `backlight()`, `setCursor()`, `print()`, `clear()`
- Non-blocking timing with `millis()`
- Button debounce / edge detection with a boolean flag
- `INPUT_PULLUP` for clean button reads without external resistors
- `unsigned long` for large time values

---

