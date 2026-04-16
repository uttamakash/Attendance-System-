# Attendance-System-
RFID-Based Attendance System using Arduino that automates attendance marking with UID authentication, LED/Buzzer feedback, and LCD display.
1. Introduction:
The RFID Based Attendance System is an IoT-enabled project designed to automate the attendance marking
process using RFID technology. This system eliminates manual attendance methods and provides a faster, more
accurate, and secure way of recording attendance. The system is built using the Arduino Uno and an RFID Module RC522, along with supporting components
such as LEDs, buzzer, and LCD display. Each user is assigned a unique RFID card, which is scanned to record
attendance. When a valid card is scanned, the system verifies the UID and marks attendance while providing visual and
audio feedback. Unauthorized cards are rejected, ensuring system security. 2. Components Used:
S.No Component Qty Purpose
1 Arduino Uno 1 Main microcontroller
2 RFID RC522 Module 1 Reads RFID card UID
3 RFID Cards/Tags 2–3 Used for attendance
S.No Component Qty Purpose
4 LED 1–2 Status indication
5 Buzzer 1 Audio alert
6 LCD Display (16x2) 1 Shows messages
7 Breadboard 1 Circuit connection
8 Jumper Wires Set Wiring
9 USB Cable 1 Power supply
3. Circuit Diagram:
Pin Connections
Component Pin Arduino Pin
RFID SDA SDA D10
RFID SCK SCK D13
RFID MOSI MOSI D11
RFID MISO MISO D12
RFID RST RST D9
LED + D2
Component Pin Arduino Pin
Buzzer + D3
LCD VCC/GND/SDA/SCL 5V/GND/A4/A5
4. Circuit Description
RFID Module → Arduino:
The RFID RC522 module communicates with Arduino using SPI protocol. When a card is brought near the
reader, it reads the unique ID (UID) and sends it to the Arduino. LED → Arduino:
The LED is used to indicate successful attendance. It glows when a valid card is detected. Buzzer → Arduino:
The buzzer provides sound feedback. A short beep indicates valid access, while a long beep indicates invalid
access. LCD Display → Arduino:
The LCD shows messages such as “Scan Card”, “Attendance Marked ”. Power Supply:
The system is powered through the Arduino USB cable connected to a computer or adapter. 5. Working
1. The system continuously waits for an RFID card. 2. When a card is scanned, the RFID module reads its Name. 3. Arduino compares the Name with stored authorized IDs. 4. If the Name matches:
a. LED turns ON
b. Buzzer beeps shortly
c. LCD displays “Attendance Marked”
5. If the NAME does not match:
a. LED remains OFF
b. Buzzer gives long beep
c. LCD displays “Access Denied”
6. Attendance can be recorded in serial monitor or database (optional). 7. Code
#include <SPI.h>
#include <MFRC522.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#define SS_PIN 10
#define RST_PIN 9
MFRC522 rfid(SS_PIN, RST_PIN);
LiquidCrystal_I2C lcd(0x27, 16, 2); // change to 0x3F if needed
#define GREEN_LED 6
#define RED_LED 7
#define BUZZER 5
String uid1 = "DBCA106";
String uid2 = "13BD354";
void setup() {
Serial.begin(9600);
SPI.begin();
rfid.PCD_Init();
pinMode(GREEN_LED, OUTPUT);
pinMode(RED_LED, OUTPUT);
pinMode(BUZZER, OUTPUT);
lcd.init();
lcd.backlight();
lcd.setCursor(0, 0);
lcd.print("Scan Card...");
}
void loop() {
if (!rfid.PICC_IsNewCardPresent()) return;
if (!rfid.PICC_ReadCardSerial()) return;
String uid = "";
for (byte i = 0; i < rfid.uid.size; i++) {
uid += String(rfid.uid.uidByte[i], HEX);
}
uid.toUpperCase();
lcd.clear();
// Card 1
if (uid == uid1) {
lcd.setCursor(0, 0);
lcd.print("Attendance OK");
lcd.setCursor(0, 1);
lcd.print("Rahul & Uttam");
digitalWrite(GREEN_LED, HIGH);
delay(2000);
digitalWrite(GREEN_LED, LOW);
}
// Card 2
else if (uid == uid2) {
lcd.setCursor(0, 0);
lcd.print("Attendance OK");
lcd.setCursor(0, 1);
lcd.print("Deepanshu Kom");
digitalWrite(GREEN_LED, HIGH);
delay(2000);
digitalWrite(GREEN_LED, LOW);
}
// Wrong Card
else {
lcd.setCursor(0, 0);
lcd.print("Access Denied");
digitalWrite(RED_LED, HIGH);
digitalWrite(BUZZER, HIGH);
delay(2000);
digitalWrite(RED_LED, LOW);
digitalWrite(BUZZER, LOW);
}
lcd.clear();
lcd.setCursor(0, 0); lcd.print("Scan Card...");
}
7. Applications
 College/School Attendance System
 Office Employee Tracking
 Library Management System
 Secure Entry Systems
 Hostel Entry Monitoring
8. Learning Outcomes
1. Hardware Interfacing — Learned to connect RFID module, LCD, and output devices with Arduino. 2. Embedded Programming — Gained experience in Arduino coding and logic building. 3. RFID Technology — Understood UID-based authentication system. 4. IoT Concepts — Learned basics of automation and smart systems. 5. System Design — Developed a real-world attendance system.
<img width="437" height="732" alt="Screenshot 2026-04-16 205017" src="https://github.com/user-attachments/assets/2be4059a-2f39-48fc-8f25-5158e7909c58" />
