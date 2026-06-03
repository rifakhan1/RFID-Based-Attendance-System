# RFID-Based-Attendance-System
RFID-based smart attendance system using Arduino Uno, MFRC522 RFID module, RTC, SD card module, and LCD display for automated attendance tracking.

## Overview

This project presents an RFID-Based Attendance System developed using Arduino Uno and RFID technology. The system automates attendance recording by identifying users through RFID cards and storing attendance information along with timestamps.

The project eliminates manual attendance procedures and provides a secure, efficient, and automated attendance management solution.

---
## Project Poster


<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/1348e7da-8013-4749-9f20-019d469eaab4" />

---

## Problem Statement

Traditional attendance systems are time-consuming and prone to errors. Students may miss attendance calls, proxy attendance can occur, and paper-based records can be misplaced or lost.

The objective of this project is to develop an automated attendance system that provides:

* High accuracy
* Faster attendance recording
* Secure data storage
* Reduced manual effort

---

## Objectives

* Automate attendance recording using RFID technology
* Improve attendance tracking accuracy
* Reduce paperwork
* Store attendance records securely
* Provide real-time attendance information

---

## Review

The project was developed after reviewing several RFID-based attendance systems and identifying limitations such as:

* High system complexity
* Limited scalability
* Lack of cloud integration
* Absence of biometric verification
* Limited remote accessibility

The proposed system focuses on simplicity, automation, and reliability.

---

## Hardware Components

| Component           | Description                    |
| ------------------- | ------------------------------ |
| Arduino Uno         | Main microcontroller           |
| RFID MFRC522 Module | RFID card reader               |
| RFID Cards/Tags     | User identification            |
| RTC Module          | Real-time timestamp generation |
| SD Card Module      | Attendance storage             |
| LCD Display         | User interface                 |
| Breadboard          | Circuit assembly               |
| Jumper Wires        | Connections                    |
| Potentiometer       | LCD contrast control           |
| Resistor            | Circuit protection             |

---

## System Block Diagram

<img width="905" height="371" alt="Screenshot 2026-06-03 101954" src="https://github.com/user-attachments/assets/a4b4447c-9471-49b2-a0d3-d81ca14a5a2d" />


---

## Flowchart

<img width="659" height="643" alt="Screenshot 2026-06-03 102027" src="https://github.com/user-attachments/assets/92a626cc-166e-42ac-bb2a-46dc5ce7bd61" />


---

## Data Flow Diagram

<img width="797" height="548" alt="Screenshot 2026-06-03 102101" src="https://github.com/user-attachments/assets/dfe8d5d2-a21f-459b-ae67-98ff0635b7f3" />


---

## Working Principle

1. User brings RFID card near the RFID reader.
2. RFID reader detects the card UID.
3. Arduino verifies the UID.
4. Current date and time are obtained from the RTC module.
5. Attendance data is stored on the SD card.
6. LCD displays attendance confirmation.
7. Attendance record becomes available for future analysis.

---

## Software Used

### Arduino IDE

Arduino IDE was used to develop, compile, and upload the source code to the Arduino Uno board.

Features:

* Code development
* Serial monitoring
* Library integration
* Debugging support

---

## Circuit Diagram

<img width="747" height="440" alt="Screenshot 2026-06-03 102356" src="https://github.com/user-attachments/assets/cbd856f0-e796-4be9-8562-a373edbcc537" />


---

## System Workflow

RFID Card → RFID Reader → Arduino Uno → RTC Module → SD Card Module → LCD Display

---

## Advantages

* Automated attendance recording
* High accuracy
* Real-time monitoring
* Reduced paperwork
* Secure attendance storage
* Easy integration with other systems
* Cost-effective operation
* Scalable architecture

---

## Limitations

* Initial hardware cost
* Dependence on power supply
* Limited RFID reading range
* Possibility of card sharing
* Periodic maintenance required
* Privacy concerns

---

## Future Scope

* GSM-based SMS notifications
* Cloud database integration
* Mobile application support
* Biometric authentication
* IoT integration
* AI-based attendance analytics
* Parent notification system
* Voice announcement system

---

## Results

### Hardware Implementation

<img width="839" height="670" alt="Screenshot 2026-06-03 102438" src="https://github.com/user-attachments/assets/d5203042-16cb-47f0-8447-0cf967d9dd85" />


### Result 1

<img width="863" height="562" alt="Screenshot 2026-06-03 102512" src="https://github.com/user-attachments/assets/c6e8543d-76a3-43f9-98d7-bf519a28255a" />


### Result 2

<img width="880" height="561" alt="Screenshot 2026-06-03 102540" src="https://github.com/user-attachments/assets/8269fa34-1509-461d-9d18-9b45279a92f5" />


### Result 3

<img width="838" height="499" alt="Screenshot 2026-06-03 102610" src="https://github.com/user-attachments/assets/4c786c8b-2ec5-49c3-8e6b-18f5eacc203f" />


---

## Applications

* Schools
* Colleges
* Universities
* Offices
* Research Laboratories
* Industrial Facilities
* Events and Conferences

---

## Conclusion

The RFID-Based Attendance System successfully automates attendance recording using RFID technology and Arduino Uno. The system improves efficiency, minimizes manual errors, enhances security, and provides reliable attendance records.

The project demonstrates the practical application of embedded systems, IoT concepts, and RFID technology for real-world automation problems.

---

## Technologies Used

* Arduino Uno
* RFID MFRC522
* Embedded C
* Arduino IDE
* RTC Module
* SD Card Module
* LCD Interface

---

## Author

Rifa

B.Tech (ECE-AI)

Indira Gandhi Delhi Technical University for Women (IGDTUW)
