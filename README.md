# Arduino-Based-Radar-Detection-System
For my Semester 1 project, I built a radar detection system using an Arduino UNO, an SG90 servo motor, and an HC-SR04 ultrasonic distance sensor. The Arduino rotates the servo across a 180-degree sweep while the ultrasonic sensor measures obstacle distances, streaming real-time proximity and angle data via serial output to map surroundings.:


# 📡 Arduino-Based Radar Detection System

An embedded hardware prototype built with an Arduino UNO, ultrasonic distance sensor, and micro servo motor to detect obstacles and map spatial proximity across a 180-degree sweep range.

---

## 📌 Overview
This project simulates real-time radar tracking by continuously sweeping a sensor head across 180 degrees. The system measures distance to nearby physical obstacles using ultrasonic pulse timings and outputs angular distance metrics via a serial stream for positional mapping and proximity detection.

---

## 🛠️ Hardware Components

- **Microcontroller:** Arduino UNO
- **Distance Sensor:** HC-SR04 Ultrasonic Distance Sensor
- **Actuator:** SG90 Micro Servo Motor
- **Prototyping:** Breadboard & Jumper Wires

---

## 🔌 Circuit Connections

| Component | Pin Name | Connected to Arduino UNO |
| :--- | :--- | :--- |
| **HC-SR04 Sensor** | VCC | `5V` |
| | GND | `GND` |
| | Trig | `Digital Pin 10` |
| | Echo | `Digital Pin 11` |
| **SG90 Servo Motor** | Red (VCC) | `5V` |
| | Black / Brown (GND) | `GND` |
| | Yellow / Orange (Signal) | `Digital Pin 9` |

---

## 💻 Software & How to Run

1. Clone or download this repository to your local machine.
2. Open the `main.ino` file using the **Arduino IDE**.
3. Connect your Arduino UNO to your computer using a USB cable.
4. Go to **Tools > Board** and select **Arduino UNO**.
5. Select the correct port under **Tools > Port**.
6. Click **Upload** to flash the code onto the microcontroller.
7. Open the **Serial Monitor** (**Tools > Serial Monitor**) and set the baud rate to **`9600`** to view live sweep angle and distance values.

---

## 📁 Repository Structure
