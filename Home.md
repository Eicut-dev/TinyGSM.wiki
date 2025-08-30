📡 TinyGSM Wiki

TinyGSM is a lightweight Arduino library that makes it easy to communicate with GSM/GPRS/4G/LTE modems using AT commands. It abstracts away the complexity of raw AT commands and gives you a simple, Arduino-friendly API for network connections, MQTT, HTTP, SMS, and more.

✨ Supported Modules

TinyGSM supports a wide range of modems, including (but not limited to):

SIMCom: SIM800, SIM808, SIM900, SIM7000, SIM7600 …

Quectel: M66, MC60, EC200, M95, BG96, EC2x …

u-blox: SARA series (GPRS/LTE)

AI Thinker: A6, A7, A20

Many others…


🚀 Getting Started
1. Install TinyGSM

You can install TinyGSM directly from the Arduino IDE Library Manager:

Open Arduino IDE.
Go to Sketch → Include Library → Manage Libraries…
Search for TinyGSM.
Click Install.

Alternatively, you can get it from GitHub:
👉 [TinyGSM-EICUT GitHub Repository](https://github.com/Eicut-dev/TinyGSM)

2. Required Hardware

An Arduino (Uno, Mega, ESP32, STM32, etc.)
A GSM/LTE module (e.g., SIM800, SIM900, A6, A7, BG95, EG25, EC200, etc.)
SIM card with data plan

🔌 Serial Communication

TinyGSM communicates with your modem using serial (UART). Depending on your Arduino board, you may need a software serial library if hardware UARTs are limited.
Why use NeoSWSerial?
The default SoftwareSerial is slow and unreliable at baud rates above 9600 bps.
Many GSM modems (like SIM800, SIM900, EC2xx) require higher speeds (19,200 / 38,400 / 115,200 bps).
NeoSWSerial is much more stable and efficient for this use case.
It only works on specific pins (on ATmega boards), but gives better performance than SoftwareSerial.
👉 In short: Use NeoSWSerial when you need reliable, higher baud rates on an Arduino Uno/Nano/Pro Mini.

3. Install NeoSWSerial

Steps to install:
Open Arduino IDE.
Go to Sketch → Include Library → Manage Libraries…
Search for NeoSWSerial.
Install it.

Or download from GitHub:
👉 [NeoSWSerial GitHub Repository](https://github.com/SlashDevin/NeoSWSerial)