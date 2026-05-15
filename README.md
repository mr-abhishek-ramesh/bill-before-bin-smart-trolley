<img width="1538" height="1022" alt="image" src="https://github.com/user-attachments/assets/0f97768b-5fcb-47cf-b1f6-dd011f508fce" /># 🛒 Bill-Before-Bin: Embedded Self-Checkout Trolley with Anti-Insertion Control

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
<img width="1448" height="1086" alt="Image" src="https://github.com/user-attachments/assets/99f59492-98a5-44c7-8f11-34f766e95f29" />

### 🔌 Hardware Setup
<img width="1402" height="1122" alt="Image" src="https://github.com/user-attachments/assets/594bd9f5-a6b4-4058-b26c-979eb7eb593d" />


### 🔧 Circuit Diagram
<img width="744" height="462" alt="Image" src="https://github.com/user-attachments/assets/69955cc5-aea8-4e70-8ccf-06778de2fa58" />


### 📊 Block Diagram
<img width="667" height="458" alt="Image" src="https://github.com/user-attachments/assets/a50fb587-26a7-4ad2-9233-5fec9f0d4f70" />


### 🔄 Flowchart
<img width="545" height="490" alt="Image" src="https://github.com/user-attachments/assets/fb213070-ae05-4389-8a55-ab2c51231ffd" />

### 🖥️ LCD Output
<img width="1800" height="2400" alt="Image" src="https://github.com/user-attachments/assets/dbd36979-ee32-439d-bf05-c75d5edf4b9d" />

### 📦 Barcode Scanning Process
<img width="1536" height="725" alt="Image" src="https://github.com/user-attachments/assets/0cabe8bc-342e-440c-b709-c3efe26fd388" />

### 📊 Excel Billing Output
<img width="1536" height="725" alt="Image" src="https://github.com/user-attachments/assets/0cabe8bc-342e-440c-b709-c3efe26fd388" />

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
