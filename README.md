# 🔐 SecureEntry OTP – GSM-Based Two-Step Time-Limited Door Access System

## 📌 Project Overview

**SecureEntry OTP** is an embedded systems-based smart door access control project developed using the LPC2148 ARM7 microcontroller and a GSM module.

The system provides secure door access through two-step authentication. Users enter their unique User ID and password using a 4×4 matrix keypad. Upon successful password verification, a One-Time Password (OTP) is generated and sent to the user's registered mobile number through GSM.

Access is granted only when the correct OTP is entered within the specified time limit. The system also supports remote access blocking and unblocking through SMS commands.

## 🎯 Objectives

- To implement secure two-step authentication for door access.
- To generate and send time-limited OTPs through GSM.
- To store user credentials and mobile numbers in EEPROM.
- To provide remote door access control using SMS commands.
- To implement password and mobile number modification.
- To develop a reliable embedded security system using ARM7.

## ✨ Features

- User ID-based authentication
- Password verification using EEPROM
- Time-limited OTP generation and verification
- GSM-based SMS communication
- Remote user blocking using `BLOCK <UserID>`
- Remote user unblocking using `UNBLOCK <UserID>`
- LCD-based user interface
- 4×4 matrix keypad input
- RTC-based time functionality
- Password and registered mobile number modification
- External interrupt-based user detail modification

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| LPC2148 | ARM7 microcontroller |
| GSM Module | SIMCOM A7662 |
| LCD | 16×2 LCD display |
| Keypad | 4×4 Matrix Keypad |
| EEPROM | AT25LC512 SPI EEPROM |
| Motor Driver | L293D |
| Door Lock | DC Motor |
| Switch | External interrupt / control input |

## 💻 Software Requirements

- Embedded C
- Keil µVision IDE
- Keil C Compiler
- Flash Magic
- ARM7 LPC2148 Development Board

##  Hardware Block Diagram
<img width="728" height="420" alt="image" src="https://github.com/user-attachments/assets/383629e0-7378-453c-9319-9795dc0c1180" />


## 🧠 Working Principle

1. The system initializes the required peripherals, including LCD, keypad, UART, SPI, RTC, and EEPROM.
2. The user enters a unique User ID through the keypad.
3. The system checks whether the user is registered and active.
4. The user enters the corresponding password.
5. The password is verified against the stored EEPROM credentials.
6. If the password is correct, the system generates an OTP.
7. The OTP is sent to the registered mobile number through the GSM module.
8. The user enters the received OTP within the specified time.
9. If the OTP is valid, access is granted and the door motor is activated.
10. If authentication fails or the OTP expires, access is denied.

### Remote Access Control

Registered users can control access through SMS commands:

| SMS Command | Function |
|---|---|
| `BLOCK <UserID>` | Blocks access for the specified user |
| `UNBLOCK <UserID>` | Restores access for the specified user |

When a user is blocked, any pending OTP is cancelled. Unblocking restores access, but the user must complete the authentication process again.

## 🔌 System Architecture

The LPC2148 acts as the central controller and interfaces with the following modules:

- **Keypad:** User ID, password, and OTP input
- **LCD:** Displays system status and authentication messages
- **GSM Module:** Sends OTP SMS and receives remote control commands
- **SPI EEPROM:** Stores user credentials and registered mobile numbers
- **RTC:** Provides time-related functionality
- **L293D Motor Driver:** Controls the door-lock DC motor
- **External Interrupt:** Initiates user detail modification mode

## 📚 Modules Implemented

| Module | Description |
|---|---|
| LCD | Displays messages and system status |
| Keypad | Reads user inputs |
| UART | Serial communication with GSM |
| GSM | SMS sending and receiving |
| SPI | SPI peripheral communication |
| SPI EEPROM | User data storage |
| OTP | OTP generation and verification |
| RTC | Real-time clock functionality |
| EINT | External interrupt handling |
| User | User credential management |
| Door | Door lock motor control |

## 🔒 Security

The system uses two-step authentication:

1. **First Factor:** User ID and password verification
2. **Second Factor:** OTP verification through the registered mobile number

The OTP is time-limited, and remote blocking functionality provides an additional access control mechanism.

## 🚀 Future Enhancements

- Integration with IoT-based remote monitoring
- Mobile application for door access management
- Cloud-based access logs
- Biometric authentication
- Improved OTP security and encryption
- Real-time unauthorized access notifications

## 👨‍💻 Technologies Used

- Embedded C
- ARM7 LPC2148
- GSM Communication
- UART
- SPI
- EEPROM
- RTC
- Keil µVision

## 📌 Conclusion

SecureEntry OTP is an embedded security system that combines password authentication, GSM-based OTP verification, EEPROM data storage, and remote SMS control to provide a secure and time-limited door access solution.

The project demonstrates practical implementation of microcontroller peripherals, serial communication protocols, embedded C programming, and hardware interfacing.
