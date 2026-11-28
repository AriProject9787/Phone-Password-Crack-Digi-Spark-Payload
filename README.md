
# 🔓 Digicrack – USB-OTG Pattern Brute Force

**Arduino-based Android Pattern Lock Security Research**

Digicrack is an experimental USB-OTG automation project that uses a DigiCombo-compatible device to simulate touchscreen gestures on a smartphone.

The project demonstrates touchscreen automation and pattern-lock security concepts for educational and authorized security testing.

## ⚙️ Project Overview

The provided Arduino sketch uses the `DigiCombo` library to:

- Simulate touchscreen taps
- Perform swipe gestures
- Generate touchscreen coordinates
- Simulate pattern-style gestures
- Demonstrate USB-OTG HID automation

## 🛠️ Requirements

### Hardware
- Arduino-compatible DigiCombo device
- USB-OTG adapter
- Android test smartphone
- USB cable

### Software
- Arduino IDE
- DigiCombo library
- Arduino-compatible firmware

## 📂 Project Structure

```text
Digicrack/
├── Digicrack.ino
└── README.md
```

## 🧠 Code Explanation

### Pattern Configuration

The sketch defines a sample four-point pattern:

```cpp
int phonePattern[4] = {0, 3, 6, 7};
```

### Repetition Counter

```cpp
int repeat = 5;
```

This variable controls the number of iterations in the demonstration.

### Touchscreen Automation

The code uses DigiCombo functions to simulate:

- Touch input
- Finger movement
- Gesture release
- Delays between actions

## 🔐 Security Research

This project highlights security considerations related to:

- Android lock-screen protection
- USB-OTG input automation
- HID device security
- Pattern-lock authentication
- Device security testing

Modern smartphones may implement attempt limits, lockout timers, and additional protections. USB-OTG automation does not guarantee that a device can be unlocked.

## ⚠️ Disclaimer

This project is intended for educational purposes and authorized security research.

- Test only on devices you own or have explicit permission to assess.
- Do not attempt to bypass another person's device security.
- Do not use this project for unauthorized access.
- Respect privacy and applicable laws.

The author is not responsible for misuse of this project.



Original code attribution retained.

## 📜 License

For educational and research use. Add an appropriate open-source license before redistribution.
