# ESP32 Captive Portal WiFi Login System

A custom ESP32-based captive portal project that creates a fake public WiFi hotspot with an **Instagram**-style login page. The system uses DNS redirection and a web server to display a captive portal interface to connected users.

> ⚠️ Educational and Research Use Only  
> This project demonstrates how captive portals, DNS spoofing, and phishing-style credential harvesting can work technically. Using this against real users without consent is unethical and may be illegal in many countries.

---

## Features

- Creates a fake WiFi hotspot using ESP32
- Captive portal with automatic redirection
- Instagram-style login page
- DNS spoofing for redirecting all traffic
- Stores submitted credentials in memory
- Admin panel to view captured credentials
- Tracks:
  - Username
  - Password
  - Client IP
  - Timestamp
- Supports Android, Apple, and Microsoft captive portal detection

---

## Technologies Used

- ESP32
- Arduino Framework
- `WiFi.h`
- `DNSServer.h`
- `WebServer.h`

Thanks to [@caronero](https://github.com/caronero)
