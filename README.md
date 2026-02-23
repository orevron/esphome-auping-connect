# Auping Bed ESPHome BLE Controller

This repository contains an [ESPHome](https://esphome.io/) configuration template (`auping-bed.yaml`) to control newer Auping Smart Base beds.

**Important Note:** The newer Auping bed systems support *only* Bluetooth Low Energy (BLE) control, whereas older versions relied on Wi-Fi. Because they lack Wi-Fi, using an ESP32 as a Bluetooth proxy is the **only** way to integrate and control these newer beds with [Home Assistant](https://www.home-assistant.io/).

By using an ESP32 and ESPHome, you can seamlessly bridge your bed's BLE interface to Home Assistant, allowing for local, secure, and instantaneous control.

## Supported ESP Boards

This project requires an ESP board that supports **both Wi-Fi and Bluetooth Low Energy (BLE)** in order to bridge the bed to Home Assistant. 

Please ensure you use a board with BLE support. **Important: Not all ESP boards support BLE.** (For example, the older ESP8266 and the ESP32-S2 do **not** have BLE built-in and will not work).

**Examples of Supported Boards:**
- ESP32 (Standard/WROOM)
- ESP32-C3
- ESP32-S3
- **SparkFun ESP32 Thing Plus C** *(Note: I successfully built and tested my project using this specific board!)*
- NodeMCU-32S

## ⚠️ Important Configuration Steps

The `auping-bed.yaml` file is provided as a **template**. Before flashing it to your ESP32, you must edit the file and fill in your specific details wherever you see a parameter formatted like `<parameter-name>`.

### Key Parameters to Change:

1. **ESP Hostname (Line 8)**: 
   ```yaml
   name: <esp-hostname>
   ```
   Replace `<esp-hostname>` with the desired network name for your ESP32 (e.g., `name: auping-controller`). This is usually assigned automatically by the ESPHome dashboard, but you'll need to define it if you're building manually.

2. **ESP Friendly Name (Line 9)**:
   ```yaml
   friendly_name: <esp-friendly-name>
   ```
   Replace `<esp-friendly-name>` with a human-readable name for your ESPHome device (e.g., `friendly_name: "Master Bedroom Bed"`).

3. **Wi-Fi Details (Lines 38-39)**:
   Ensure your `wifi_ssid` and `wifi_password` secrets are set in your ESPHome `secrets.yaml` so the ESP32 can connect to your local network.

4. **Bed MAC Address (Line 87)**:
   ```yaml
   mac_address: "<bed-mac-address>"
   ```
   You must replace this with the BLE MAC address of your Auping bed.
   *Tip: Once you flash the ESP32 for the first time, look at the ESPHome logs. The `esp32_ble_tracker` is configured to log devices named "AUPING". When it finds your bed, it will print the MAC address in the logs!*

5. **Passkey Verification (Lines 105-112)**:
   The configuration defaults to replying with `000000` for the bed's passkey request. If your bed requires a different passkey (often `123456` or a PIN displayed on the Auping app/bed), update the `passkey: 000000` line accordingly.

---

## Features

- **Dynamic MAC Recovery**: Re-establishes connections effortlessly and stores MAC info in Non-Volatile Storage (NVS) to survive ESP32 reboots.
- **Double-Sided & Single-Sided Bed Support**: This configuration fully supports double-sided beds (moving both sides simultaneously) as well as single-sided ones. Preset commands map natively to the corresponding `C21A` / `C22A` characteristics.
- **Signal Diagnostics**: Sensors integrated to report BLE & WiFi signal strength to Home Assistant.

---

## Extra Information: The Reverse Engineering Process

For the enthusiasts who want to know how this was made possible, here is a summary of the journey to reverse-engineer the Auping Connect system:

### 1. Decompiling the Android App
The journey started with decompiling the official "Auping Connect" Android APK (`nl.auping.connect.apk`). By digging through the heavily obfuscated Java classes, the inner workings of the `CBleBedControlService` were revealed. This provided the crucial insight into how the official app sends packets and manages Bluetooth sessions.

### 2. Authentication and Binding Process
One of the main challenges was understanding the binding process. Standard BLE connections usually just read/write characteristics, but Auping uses **Security Manager Protocol (SMP) Pairing**. The ESP32 needed to act as a proper BLE central device and bond securely. 

By analyzing the decompiled code and analyzing BLE traffic, it was found that the bed strictly requests SMP pairing and often expects a simple passkey (`000000`). Implementing `esp32_ble: io_capability: keyboard_only` in ESPHome allowed the ESP32 to successfully reply to this passkey request and establish a secure, bonded connection.

### 3. Discovering Services and Characteristic UUIDs
The deep dive into the code revealed the specific GATT Service and Characteristic UUIDs required for bed movements:
- **Main Service**: `53653241-7570-696E-6743-6F6E6E656374` (Decodes to `Se2AupingConnect`)
- **Characteristic (Side A)**: `43323141-7570-696E-6743-6F6E6E656374` (`C21A`)
- **Characteristic (Side B)**: `43323241-7570-696E-6743-6F6E6E656374` (`C22A`)

### 4. Constructing the Payload
Through further log analysis, the data structure for commanding the bed was identified. Movement commands expect an 8-byte hexadecimal array: `[pos, pos, pos, pos, speed, speed, speed, speed]`.
- For a Dual-bed moving both at once, the app sends commands like `0x84`, `0x85`, or `0x86` to **both** C21A and C22A characteristics.
- For a Single-side bed (or individual control), it uses `0x80`, `0x81`, or `0x82` dispatched to the specific characteristic (C21A or C22A).

By combining all this knowledge, the `auping-bed.yaml` configuration was engineered, allowing anyone to reliably reproduce the exact BLE payloads from an ESP32!
