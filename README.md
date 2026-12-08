🌡️ Temperature Monitoring & Alert System

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino_Uno-blue?style=for-the-badge&logo=arduino" />
  <img src="https://img.shields.io/badge/Language-Embedded_C-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sensor-LM35-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Proteus-purple?style=for-the-badge" />
</p>📌 Project Overview

The Temperature Monitoring and Alert System is an embedded system designed to monitor temperature using a sensor connected to an Arduino microcontroller.

The system continuously reads temperature values and compares them with a predefined threshold. When the temperature exceeds the threshold, an alert is activated.

🎯 Objectives

- Monitor temperature continuously.
- Interface a temperature sensor with Arduino.
- Implement threshold-based decision logic.
- Generate alerts during abnormal temperature conditions.
- Understand sensor interfacing and embedded control.

🛠️ Components Required

Component| Purpose
Arduino Uno| Main controller
LM35 Sensor| Temperature measurement
LEDs| Status indication
Buzzer| Alert indication
Resistors| Current limiting
Breadboard| Circuit assembly
Jumper Wires| Connections

⚙️ Working Principle

1. Arduino initializes the temperature sensor.
2. The sensor measures the surrounding temperature.
3. Arduino reads the analog sensor output.
4. The analog value is converted into temperature.
5. Temperature is compared with a predefined threshold.
6. If temperature exceeds the threshold, the warning LED and buzzer activate.
7. Otherwise, the normal LED remains active.

💻 Pseudocode

START

Initialize Arduino
Initialize temperature sensor
Configure LED pins
Configure buzzer pin

Set temperature threshold = 40°C

WHILE system is running:

    Read analog sensor value

    Convert analog value into temperature

    Display temperature reading

    IF temperature > threshold:

        Turn ON warning LED
        Turn ON buzzer
        Turn OFF normal LED

    ELSE:

        Turn ON normal LED
        Turn OFF warning LED
        Turn OFF buzzer

    END IF

END WHILE

STOP

✨ Key Features

- 🌡️ Continuous temperature monitoring
- 📊 Sensor data processing
- 🚨 Automatic alert generation
- 💡 LED status indication
- 🔔 Buzzer warning system

📊 Expected Output

Temperature Condition| System Response
Below or equal to 40°C| Normal LED ON
Above 40°C| Warning LED and buzzer ON

🌍 Applications

- Industrial temperature monitoring
- Home temperature monitoring
- Electronic equipment protection
- Laboratory monitoring
- Temperature alert systems

🚀 Future Enhancements

- Add LCD temperature display.
- Integrate Wi-Fi or Bluetooth.
- Send mobile notifications.
- Store temperature readings.
- Add automatic cooling fan control.

🏁 Conclusion

This project demonstrates temperature sensor interfacing and threshold-based control using Arduino and Embedded C. It provides practical experience in real-time monitoring, analog input processing and alert generation.

---

<p align="center">
  ⭐ <b>Developed as an Embedded Systems Project</b> ⭐
</p>
