# 🛒 Bill-Before-Bin: Embedded Self-Checkout Trolley with Anti-Insertion Control

<p align="center">
  <img width="1448" height="1086" alt="Image" src="https://github.com/user-attachments/assets/1651567f-2823-4b70-8d9e-ec9ea55119b0" />
</p>

<p align="center">
  <b>🚀 Smart Retail Automation | 🔐 Anti-Theft Control | ⚡ Faster Checkout</b>
</p>

---

## 📌 Overview
**Bill-Before-Bin** is an embedded smart shopping trolley system designed to reduce billing queues, prevent unscanned item insertion, and improve supermarket checkout efficiency.

The system follows a **scan-before-insert** mechanism. Customers scan product barcodes before placing items into the trolley. After a valid scan, the servo-controlled lid opens, the bill updates on the LCD display, and transaction data is stored in an Excel-based billing system.

---

## ❗ Problem Statement
Traditional supermarket billing systems are time-consuming and often create long queues during peak hours. Manual billing may cause errors and increases the risk of theft or unbilled items.

This project provides an automated and secure self-checkout trolley solution.

---

## ✨ Key Features
- 📦 Barcode-based product scanning
- 🔐 Scan-before-insert anti-theft mechanism
- ⚙️ Servo motor controlled trolley lid
- 💰 Real-time bill display using LCD
- 🪪 RFID authentication for secure trolley access
- 📱 QR-code payment support
- 📊 Excel-based billing record storage
- 🛒 Unique trolley ID for billing counter verification
- 🔔 Buzzer and LED indication for user feedback

---

## 🧰 Technologies Used
- 🔌 ESP32 Microcontroller
- 📦 Barcode Scanner
- 🪪 RFID Module and Tag
- ⚙️ Servo Motor
- 🖥️ LCD Display
- 🔔 Buzzer, LED, Push Button
- 💻 Arduino IDE / Embedded C
- 📊 Microsoft Excel for billing records
- 🌐 IoT and Embedded Systems concepts

---

## 🔄 System Workflow
1. 🧾 Customer scans the product barcode.
2. ⚡ ESP32 reads and validates the scanned product data.
3. 💰 Product name and price are updated in the bill.
4. ⚙️ Servo motor opens the trolley lid after successful scanning.
5. 🛒 Customer places the item inside the trolley.
6. 🖥️ LCD displays the current bill amount.
7. 📱 Customer completes payment using the QR code.
8. 🪪 Biller verifies payment and uses RFID authentication to unlock/reset the trolley.
9. 📊 Billing data is stored in Excel for records.

---

## 🧩 Hardware Components
- ESP32 WiFi Module
- Barcode Scanner Module
- RFID Reader and RFID Tag
- Servo Motor
- LCD Display
- Buzzer
- LED
- Push Button
- Power Supply

---

## 🖼️ Project Images

### 🛒 Prototype Model
![Prototype](<img width="1448" height="1086" alt="Image" src="https://github.com/user-attachments/assets/1651567f-2823-4b70-8d9e-ec9ea55119b0" />)

### 🔌 Hardware Setup
![Hardware Setup](screenshots/hardware-setup.jpg)

### 🔧 Circuit Diagram
![Circuit Diagram](screenshots/circuit-diagram.png)

### 📊 Block Diagram
![Block Diagram](screenshots/block-diagram.png)

### 🔄 Flowchart
![Flowchart](screenshots/flowchart.png)

### 🖥️ LCD Output
![LCD Output](screenshots/lcd-output.jpg)

### 📦 Barcode Scanning Process
![Barcode Scanning](screenshots/barcode-scanning.jpg)

### 📊 Excel Billing Output
![Excel Billing Output](screenshots/excel-output.png)

---

## ✅ Advantages
- ⏱️ Reduces billing queue and waiting time
- 🔐 Prevents unscanned product insertion
- 😊 Improves customer convenience
- 👨‍💼 Reduces cashier workload
- 🧾 Minimizes manual billing errors
- 🛡️ Improves retail security

---

## 🚀 Future Enhancements
- ☁️ Cloud database integration
- 📱 Mobile application support
- 💳 UPI payment gateway integration
- 🤖 AI-based product recognition
- 📦 Smart inventory tracking
- 🔋 Battery optimization for continuous operation

---

## 📁 Repository Structure
```text
bill-before-bin-smart-trolley/
├── README.md
├── source-code/
│   └── esp32/
├── software/
│   └── excel-billing/
├── hardware/
├── circuit-diagram/
├── block-diagram/
├── flowchart/
├── screenshots/
├── docs/
└── presentation/
