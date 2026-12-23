Arduino-Based Light Detection & Automatic LED Control System

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Arduino_UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Hardware%20Automation-orange?style=for-the-badge" />
</p>📌 Overview

An Arduino-based automatic lighting system that detects ambient light using a Light Dependent Resistor (LDR) and automatically controls an LED. Developed during a hackathon on 4–5 December 2026, this project demonstrates the fundamentals of sensor interfacing, analog signal processing and hardware automation.

✨ Features

- Automatic LED ON/OFF control based on surrounding light.
- Real-time ambient light detection using an LDR.
- Arduino UNO-based control system.
- Threshold-based decision-making.
- Live sensor readings through the Serial Monitor.
- Simple, low-cost and beginner-friendly implementation.

🛠️ Hardware Requirements

- Arduino UNO
- LDR Sensor
- LED (5mm)
- Resistors
- Breadboard
- Jumper Wires
- USB B Cable

🔌 Pin Connections

Component| Arduino Pin
LDR voltage divider output| A0
LED (through resistor)| Digital Pin 8
Ground| GND
Voltage divider supply| 5V and GND

⚙️ Working Principle

1. The LDR detects changes in ambient light intensity.
2. The Arduino reads the sensor value through analog pin A0.
3. The sensor reading is compared with a predefined threshold of 500.
4. If the reading is below 500, the LED turns ON.
5. If the reading is 500 or above, the LED turns OFF.

Sensor Reading| LED Status
Below 500| ON 💡
500 or above| OFF

💻 Arduino Code

const int ldrPin = A0;
const int ledPin = 8;
int threshold = 500;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int lightValue = analogRead(ldrPin);
  Serial.println(lightValue);

  if (lightValue < threshold) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  delay(200);
}

🚀 How to Run

1. Assemble the circuit using the components listed above.
2. Connect the Arduino UNO to your computer.
3. Open Arduino IDE.
4. Select Arduino UNO and the correct port.
5. Upload the source code.
6. Open Serial Monitor at 9600 baud.
7. Cover and uncover the LDR to observe the sensor readings and LED response.
8. Adjust the threshold according to your circuit and lighting conditions.

🔮 Future Improvements

- Automatic threshold calibration.
- Hysteresis to prevent rapid switching.
- PWM-based LED brightness control.
- Energy consumption monitoring.
- Multiple sensor and lighting-zone integration.
- Smart home and wireless connectivity.

👨‍💻 Project Team

Name|             | Roll Number
Maheshwar Kumar   | 26CS475
Suman Sumar Nayak | 26AD198
Bhola Sah.        | 26AD196
Suman Kumar Das   | 26CS466
Shambhu Sah Teli  | 26CS472

Institution: KPR Institute of Engineering and Technology, Coimbatore
Department: Computer Science and Engineering
Event: Hackathon | 4–5 December 2026

📚 Learning Outcomes

Arduino programming, sensor interfacing, analog input processing, electronic circuit assembly, troubleshooting and teamwork.

📄 Documentation

The complete project report includes system architecture, implementation details, circuit connections, prototype photographs and source code.

🤝 Contributions

Suggestions and improvements are welcome. Feel free to fork this repository and contribute.

📜 License

Created for educational and learning purposes.
