# Arduino Ultrasonic Radar System

A complete radar system project that combines Arduino hardware with a Processing visualization interface to detect and display objects in real-time using an ultrasonic sensor and servo motor.

## Project Overview

This project creates a functional radar display using:
- **Arduino microcontroller** to control hardware and collect sensor data
- **Ultrasonic sensor (HC-SR04)** to measure distances to objects
- **Servo motor** to rotate the sensor across a 150-degree range
- **Processing visualization** to display real-time radar data on a computer screen

The system scans continuously from 15° to 165°, measuring distances and transmitting data via serial communication to a Processing application that renders an interactive radar display.

---

## System Architecture

### Hardware Components

| Component | Model/Type | Purpose |
|-----------|-----------|---------|
| Microcontroller | Arduino Board | Main controller and sensor interface |
| Distance Sensor | HC-SR04 Ultrasonic Sensor | Measures object distance (up to 40cm advertised range) |
| Servo Motor | Standard Servo | Rotates the sensor across a 150-degree arc |
| Serial Connection | USB Cable | Communicates with Processing application |
| Power Supply | USB/Battery | Powers Arduino and servo motor |

### Pin Configuration (Arduino)

- **Trigger Pin (Trig)**: Pin 11 - Sends ultrasonic pulse
- **Echo Pin**: Pin 12 - Receives ultrasonic echo
- **Servo Signal**: Pin 9 - Controls servo motor position

---

## Software Components

### 1. Arduino Code (`Arduino_Radar.ino`)

The Arduino sketch performs the following:

- **Initialization**: Configures pins for input/output (Trigger as OUTPUT, Echo as INPUT)
- **Scan Loop**: Sweeps servo from 15° to 165°, then back to 15°
- **Distance Calculation**: Measures ultrasonic pulse travel time and converts to centimeters
- **Serial Transmission**: Sends angle and distance pairs in format: `angle,distance.`

#### Distance Calculation Formula
```
distance = (duration × 0.034) / 2
```
Where:
- `duration` = time for sound to travel (microseconds)
- `0.034` = speed of sound conversion factor
- Divided by 2 because sound travels to object and back

#### Serial Data Format
- Format: `angle,distance.`
- Example: `45,23.` (45 degrees, 23 cm)
- Delimiters: Comma separates angle/distance, period terminates data packet

### 2. Processing Visualization (`Processing_Radar.pde`)

The Processing application displays real-time radar visualization with:

#### Display Elements
- **Radar Grid**: Concentric circles at 10cm intervals (up to 40cm range)
- **Angle Lines**: Radial lines marking 0°, 30°, 60°, 90°, 120°, 150°
- **Scanning Line**: Green line rotating with sensor angle
- **Distance Line**: Red line connecting detected objects to center
- **HUD Information**: Displays current angle, distance, and status (In Range/Out of Range)
- **Motion Blur Effect**: Creates visual continuity with fade effect

#### Color Scheme
- **Green (98, 245, 31)**: Radar grid, scanning line, UI text
- **Red (255, 10, 10)**: Detected objects
- **Black**: Background with transparency for fade effect

#### Key Features
- Real-time serial data reception from Arduino
- Automatic scaling from centimeters to display pixels
- Out-of-range detection (objects >40cm marked as "Out of Range")
- SciCraft branding visible on display
- Responsive to viewport resolution

---

## Setup Instructions

### Hardware Setup

1. **Connect Ultrasonic Sensor**
   - Trigger pin → Arduino Pin 11
   - Echo pin → Arduino Pin 12
   - VCC → Arduino 5V
   - GND → Arduino GND

2. **Connect Servo Motor**
   - Signal wire → Arduino Pin 9
   - VCC → Arduino 5V
   - GND → Arduino GND

3. **USB Connection**
   - Connect Arduino to computer via USB cable

### Software Prerequisites

- **Arduino IDE** (1.8.0 or later)
- **Processing IDE** (3.5.4 or later)
- **Arduino Libraries**: Servo library (included with Arduino IDE)

### Installation Steps

#### Arduino Setup
1. Open Arduino IDE
2. Load `Arduino_Radar.ino`
3. Select your board type (Tools → Board)
4. Select COM port (Tools → Port)
5. Click Upload

#### Processing Setup
1. Open Processing IDE
2. Load `Processing_Radar.pde`
3. **IMPORTANT**: Update the serial port in the code:
   ```processing
   myPort = new Serial(this,"COM7", 9600);
   ```
   Change `"COM7"` to your Arduino's COM port

4. **OPTIONAL**: Adjust screen resolution if needed:
   ```processing
   size (1200, 700); // Change resolution here
   ```
5. Click Run or press Ctrl+R

### Finding Your Arduino COM Port

**On Windows:**
- Open Device Manager (Devmgmt.msc)
- Expand "Ports (COM & LPT)"
- Look for "Arduino" or "USB Serial Device"
- Note the COM number (e.g., COM3, COM7)

**In Arduino IDE:**
- Go to Tools → Port
- Select the appropriate COM port

---

## Operating Instructions

### Starting the System

1. **Power on Arduino**: Connect USB cable or battery
2. **Start Processing**: Run the sketch (Ctrl+R)
3. **Observe Radar**: The display shows real-time scanning data

### Understanding the Display

- **Green rotating line**: Current scanning angle (15° to 165°)
- **Red lines**: Detected objects at current angle
- **Angle display**: Shows current servo angle (0-150°)
- **Distance display**: Shows distance in centimeters (if <40cm)
- **Range indicator**: "In Range" or "Out of Range" status
- **Distance markers**: 10cm, 20cm, 30cm, 40cm reference lines

### Troubleshooting

| Issue | Solution |
|-------|----------|
| No data appearing | Check COM port matches Arduino port, verify serial baud rate (9600) |
| Servo not moving | Verify Pin 9 connection, check servo power supply |
| Distance readings seem wrong | Check ultrasonic sensor connections to pins 11 & 12 |
| Processing crashes | Ensure screen resolution is available, reduce window size if needed |
| Partial or jumpy display | Reduce Processing window size, check serial cable connection quality |

---

## Technical Specifications

### Scan Parameters
- **Angular Range**: 15° to 165° (150° total sweep)
- **Scan Speed**: ~30ms per degree (5° per second approximation)
- **Full Rotation**: ~10 seconds (15→165 + 165→15)
- **Detection Range**: 0-40cm (functional range), up to ~400cm theoretical

### Serial Communication
- **Baud Rate**: 9600
- **Data Format**: `angle,distance.`
- **Update Rate**: ~60 updates per second (per degree multiplied by scan cycles)

### Processing Display
- **Default Resolution**: 1200×700 pixels
- **Refresh Rate**: Processing default (typically 60 fps)
- **Color Depth**: Full RGB (millions of colors)

---

## Advanced Customization

### Adjusting Detection Range

In `Processing_Radar.pde`, modify the range limit:
```processing
if(iDistance<40){  // Change 40 to desired maximum distance
    // draw object
}
```

### Changing Scan Speed

In `Arduino_Radar.ino`, modify the delay:
```cpp
delay(30);  // Change to 50 for slower scan, 20 for faster
```

### Adjusting Servo Sweep Range

In `Arduino_Radar.ino`, modify the loop bounds:
```cpp
for(int i=15; i<=165; i++)  // Change 15 and 165 to desired angles
```

### Changing Colors

In `Processing_Radar.pde`, modify RGB values:
```processing
fill(98,245,31);    // Green color
stroke(255,10,10);  // Red color
```

---

## Project Performance Notes

- **Accuracy**: HC-SR04 typically accurate to ±3cm
- **Response Time**: ~60ms cycle time for full measurement
- **Power Consumption**: Approximately 100-200mA (Arduino + Servo + Sensor)
- **Maximum Objects**: Can track infinite objects (displays angle only)

---

## Files Structure

```
Radar_System/
├── Arduino_Radar/
│   └── Arduino_Radar.ino      # Arduino microcontroller code
├── Processing_Radar/
│   └── Processing_Radar.pde   # Processing visualization code
└── README.md                   # This file
```

---

## Credits & Attribution

**Project Creator**: SciCraft (as indicated in the Processing display)

This is an educational robotics project designed to demonstrate:
- Serial communication between microcontrollers and computers
- Real-time data visualization
- Hardware sensor integration
- Motion control with servo motors

---

## License & Usage

This project is provided for educational and personal use. Feel free to modify, extend, and adapt for your needs.

---

## Future Enhancement Ideas

- [ ] Add multiple ultrasonic sensors for expanded detection area
- [ ] Implement object tracking across multiple scans
- [ ] Add data logging to file
- [ ] Create 3D visualization
- [ ] Add Wi-Fi connectivity for remote monitoring
- [ ] Implement obstacle avoidance algorithm
- [ ] Add temperature compensation for distance calculations
- [ ] Create mobile app interface

---

## Troubleshooting Guide

### Common Issues and Solutions

**Arduino not communicating with PC:**
- Verify USB cable and COM port
- Install CH340 driver if needed (for some Arduino clones)
- Check serial monitor in Arduino IDE first

**Servo stuttering or not smooth:**
- Ensure servo power supply is adequate (>5V, 500mA)
- Check servo signal wire connection
- Reduce Arduino sketch complexity if needed

**Inaccurate distance readings:**
- Ensure ultrasonic sensor is clean and unobstructed
- Room temperature affects sound speed; sensor is calibrated for ~20°C
- Check for sensor interference from other devices
- Verify trigger/echo pin connections

**Processing display issues:**
- Reduce window size if performance is poor
- Check graphics card drivers
- Ensure Processing IDE is up to date

---

## Contact & Support

For issues, questions, or suggestions, refer to the original code and Arduino/Processing documentation:
- Arduino Reference: https://www.arduino.cc/reference/
- Processing Reference: https://processing.org/reference/
- HC-SR04 Datasheet: Available through standard sensor documentation

---

**Last Updated**: 2026  
**Version**: 1.0
