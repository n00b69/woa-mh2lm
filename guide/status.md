# Project status

![Windows running on LG G8X ThinQ + LG DualScreen G8X ThinQ](https://raw.githubusercontent.com/n00b69/woa-mh2lm/refs/heads/main/mh2lm+dualscreen.png)

- Device: **LG G8X ThinQ (mh2lm)**
- Current **Driver** version: v2612.26
- Current **UEFI** version: v2612.26


# Simple status

| Feature                | Notes                                           | Status         |
|------------------------|-------------------------------------------------|----------------|
| 🔊 Audio               |                                                 | ✅            |
| 🔋 Battery             |                                                 | ✅            |
| 🎆 GPU                 |                                                 | ✅            |
| 👆 Touch               | 10-point Multi-touch                                                | ✅            |
| 🪵 USB                 |                                                 | ✅            |
| 🖥 DisplayPort                 |  Works with certain adapters only             | ✅            |
| 🗺 DualScreen                 |                                                 | ✅            |
| 🔌 Charging              |                                    | ✅            |
| 💾 SD card                 | Windows cannot be installed on an SD card, but SD cards work in Windows | ✅            |
| 🔵 Bluetooth           |                                                 | ✅            |
| 🌐 Wi-Fi                |                                                 | ✅            |
| 📶 Cellular services       | SIM card must be in SIM1, calling and SMS does not work             | ✅            |
| ⌨️ Side buttons        |                                                 | ✅            |
| 🖊 Accessories        |                           | ✅            |
| 🛡️ Security                 | Partial                                    | ⚠️            |
| 🛰️ GPS                 |                                                 | ✅            |
| 🧭 Sensors              |                                                 | ✅            |
| 📳 Vibration motor     |                                                 | ✅            |
| 🔦 Flashlight          | Partial         | ⚠️            |
| 💽 Virtualization              | Only WSL 1                                                | ❌            |
| 📷 Camera              |                                                 | ✅            |


# Detailed status

## 🔊 Audio

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| 🔉 Bottom speaker       |                                             | ✅            |
| 🔉 Top speaker              |                                             | ✅            |
| 🎧 3.5mm headphone jack |                                             | ✅            |
| 🎧 Hi-Fi Quad DAC        |                                             | ✅            |
| 🎙️ Internal top mic       |                                             | ✅            |
| 🎙️ Internal bottom mic |                                             | ✅            |


## 🎆 GPU

| Feature                | Notes                               | Status         |
|------------------------|-------------------------------------|----------------|
| ✨ Multi-core support  |                        | ✅            |
| 🔆 Brightness control  |                        | ✅            |
| 🎆 x64 emulation      |  Only in Windows 11                          | ✅            |


## 🪵 USB & Charging

| Feature                         | Notes                                                            | Status         |
|---------------------------------|------------------------------------------------------------------|----------------|
| 🪵 USB-Fn (Charging & MTP)   | The MTP connection takes 10+ minutes to be recognized by the target machine                 | ✅            |
| 🪵 USB-Host (OTG)              |               | ✅            |
| 🔌 Charging (USB)             |                           | ✅            |
| 🔌 Charging (Wireless)             |                           | ✅            |
| 🖥 DisplayPort                 |              | ✅            |


## 📶 Cellular services

| Feature                | Notes                               | Status         |
|------------------------|-------------------------------------|----------------|
| 📶 Cellular data (2G)   | SIM card must be in SIM1, unsupported in some regions      | ✅            |
| 📶 Cellular data (3G)   | SIM card must be in SIM1, unsupported in some regions      | ✅            |
| 📶 Cellular data (4G)   | SIM card must be in SIM1                    | ✅            |
| 📞 Cellular calls           |                   | ❌            |
| 💬 SMS                          |                   | ❌            |


## 🌐 Wi-Fi

| Feature                | Notes                               | Status         |
|------------------------|-------------------------------------|----------------|
| 🌐 Wi-Fi (2.4 Ghz)   |                             | ✅            |
| 🌐 Wi-Fi (5 Ghz)      |                             | ✅            |
| 📡 Wi-Fi Direct        |                             | ✅            |
| 🖥 Miracast             |                             | ✅            |


## ⌨️ Side buttons

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| ⌨️ Volume up button       | Volume up + power to take a screenshot does not work when DualScreen is connected      | ✅            |
| ⌨️ Volume down button  |                                                 | ✅            |
| ⌨️ Power button               |                                                 | ✅            |
| ⌨️ Assistant button         | Opens the start menu         | ✅            |


## 🖊 Accessories

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| 🗺 DualScreen                 |                                                 | ✅            |
| 🗺 DualScreen cover display  |                                       | ✅            |
| 💻 Smart Cover Mode           | Puts device to sleep when DualScreen is closed      | ✅            |


## 🛡️ Security

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| 🛡️ TPM                 | Software-backed. Doesn't support versions below Windows 11 22H2, or above Windows 11 24H2 26100.7171 | ✅            |
| 🛡️ Security processor      | Unavailable                          | ❌            |
| 🔒 BitLocker      | Available but not recommended                              | ✅            |
| 🛡️ Secure Boot      |                           | ✅            |
| 🛡️ Windows Hello Biometrics      |                                | ✅            |


## 🧭 Sensors

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| 🧭 Accelerometer       |                                             | ✅            |
| 🧭 Gyroscope           |                                             | ✅            |
| 🧭 Light sensor        |                                             | ✅            |
| 🧭 Magnetometer        |                                             | ✅            |
| 🧭 Proximity           |                                             | ✅            |
| 🧬 Fingerprint scanner |                                                 | ✅            |
| 🏷️ NFC                 |                                                 | ❌            |


## 📸 Camera

| Feature                | Notes                                       | Status         |
|------------------------|---------------------------------------------|----------------|
| 🔦 Flashlight    | Accessible only from the Windows Camera app         | ⚠️            |
| 📸 Camera flash                    |                | ✅            |
| 📸 Main back camera           |                | ✅            |
| 📸 Ultrawide back camera   |                | ✅            |
| 📸 Front camera                    |                | ✅            |














