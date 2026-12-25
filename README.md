# ⚡ Smart Energy Meter Using IoT

## 📌 Project Overview

The **Smart Energy Meter using IoT** is an energy monitoring system designed to modernize traditional electricity meters through Internet of Things (IoT) technology.

The system uses voltage and current sensors to measure electrical parameters and an ESP32 microcontroller to process the collected data. The measured values are displayed locally on an LCD and remotely through a cloud-based IoT dashboard using **Blynk**.

This project enables users to monitor electricity consumption in real time, understand their energy usage, and support efficient energy management.

## 🎯 Objectives

- Measure electrical voltage and current.
- Calculate and monitor power and energy consumption.
- Display real-time electrical parameters on an LCD.
- Enable remote monitoring through an IoT dashboard.
- Support efficient electricity usage and energy conservation.

## 🏗️ System Architecture

The system follows this architecture:

**AC Power Supply → Voltage & Current Sensors → ESP32 → LCD Display + Blynk IoT Dashboard**

### Working Principle

1. The ZMPT101B voltage sensor measures the AC supply voltage.
2. The SCT103 current sensor measures the current flowing through the load.
3. The ESP32 receives and processes the sensor readings.
4. Electrical parameters such as voltage, current, power, and energy are monitored.
5. The LCD displays the measured values locally.
6. The ESP32 uses Wi-Fi connectivity to send data to the Blynk IoT platform.
7. Users can remotely monitor electricity consumption through the dashboard.

## 🔧 Hardware Components

| Component               | Purpose                                               |
| ----------------------- | ----------------------------------------------------- |
| ESP32 Development Board | Processes sensor data and provides Wi-Fi connectivity |
| ZMPT101B Voltage Sensor | Measures AC voltage                                   |
| SCT103 Current Sensor   | Measures AC current                                   |
| 16×2 LCD Display        | Displays electrical parameters                        |
| 10kΩ Resistors          | Used in the sensor interface circuit                  |
| 100Ω Resistor           | Used in the circuit                                   |
| 10µF Capacitor          | Used in the sensor interface circuit                  |

## 💻 Software & Technologies

- **Programming Language:** Embedded C/C++
- **Microcontroller Platform:** ESP32
- **IDE:** Arduino IDE
- **IoT Platform:** Blynk
- **Communication:** Wi-Fi
- **Display:** 16×2 LCD

## 📊 Parameters Monitored

The system monitors the following electrical parameters:

| Parameter    | Description                         |
| ------------ | ----------------------------------- |
| Voltage (V)  | Electrical potential difference     |
| Current (A)  | Current flowing through the load    |
| Power (W)    | Electrical power consumed           |
| Energy (kWh) | Total electrical energy consumption |

## 🧪 Implementation

The project is implemented in four major stages:

**1. Hardware Setup**

- Interface the ZMPT101B voltage sensor and SCT103 current sensor with the ESP32.
- Connect the LCD display.
- Assemble the circuit according to the circuit diagram.

**2. Programming**

- Develop ESP32 firmware using Arduino IDE.
- Integrate the required sensor, LCD, and Wi-Fi libraries.
- Process the measured electrical parameters.

**3. IoT Integration**

- Configure the Blynk IoT dashboard.
- Establish Wi-Fi communication between ESP32 and Blynk.
- Display real-time electrical measurements on the dashboard.

**4. Testing and Validation**

- Test the system under different electrical loads.
- Verify voltage, current, and power readings.
- Check real-time data updates on both LCD and Blynk dashboard.

## 📈 Results

The implemented system demonstrates:

- Measurement of voltage, current, and power.
- Real-time display of electrical parameters on the LCD.
- Remote monitoring through the Blynk IoT dashboard.
- Improved accessibility to electricity consumption information.

  <img width="540" height="641" alt="WhatsApp Image 2024-12-22 at 22 51 19_71fd4674" src="https://github.com/user-attachments/assets/90bd034c-27dc-4b1e-8975-9bf20fe71706" />

  <img width="1464" height="901" alt="iot(1)" src="https://github.com/user-attachments/assets/a73691da-274a-4271-850e-a42d253fefed" />



## 🌍 Applications

- Residential electricity monitoring.
- Industrial energy management.
- Smart grid monitoring systems.
- Electricity consumption monitoring for utility applications.

## 🚀 Future Enhancements

- Integration of renewable energy monitoring systems.
- AI-based energy consumption prediction.
- Development of a dedicated mobile application.
- Push notifications for abnormal energy consumption.
- Multi-user and multi-location energy monitoring.

## 📚 References

1. ZMPT101B Voltage Sensor Datasheet.
2. SCT103 Current Sensor Datasheet.
3. ESP32 Technical Documentation.
4. Arduino IDE Official Documentation.
5. Blynk IoT Platform Documentation.
