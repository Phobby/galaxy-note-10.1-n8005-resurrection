# Samsung Galaxy Note 10.1 (GT-N8005/N8000) Custom ROM Installation Guide

This guide details how to breathe new life into your 2012 **Samsung Galaxy Note 10.1** by upgrading it to Android 9 (LineageOS 16.0) and transforming it into a dedicated e-book reader and note-taking tablet.

> **Warning:** This process will void your warranty and erase all data on the device. The user assumes all responsibility for any issues that may arise.

---

## 🛠 Prerequisites & Resources

To simplify the process, all necessary files—including drivers, tools, and the firmware—have been verified for compatibility and bundled into a single package.

### 📦 Download the All-in-One Bundle
You can download the complete software package (contains: Samsung Drivers, Odin, TWRP, LineageOS 16.0, and OpenGApps) from the link below:

* **[Download Galaxy Note 10.1 (N8005) Resources Bundle](https://github.com/Phobby/galaxy-note-10.1-n8005-resurrection/releases/tag/v1.0)**

---

### 🔍 What’s inside the bundle?
| Resource | Filename / Version | Description |
| :--- | :--- | :--- |
| **USB Drivers** | `SAMSUNG_USB_Driver_v1.7.59.0` | Required for PC to recognize the tablet. |
| **Flash Tool** | `Odin3_v3.14.4` | Official Samsung firmware flashing tool. |
| **Recovery** | `twrp-3.5.0_9-1-n8000.img.tar` | Custom recovery for GT-N8005/N8000. |
| **System (ROM)** | `lineage-16.0-n8000-unofficial.zip` | Android 9.0 (Pie) OS image. |
| **Google Apps** | `open_gapps-arm-9.0-pico.zip` | Play Store and Google Services. |

> **Pro Tip:** Extract the ZIP file to your desktop for easy access during the installation process.

## 🚀 Installation Steps

### Step 1: Flashing TWRP
1. Power off the tablet. Press **Power + Volume Down** to enter **Download Mode**. Press **Volume Up** to continue when prompted.
2. Run Odin as an administrator and connect the tablet via USB.
3. In Odin, click the **AP** button and select the `.tar` TWRP file.
4. **CRITICAL:** Go to the `Options` tab and **uncheck Auto Reboot**.
5. Click **Start**. Once Odin displays "PASS", disconnect the cable.

### Step 2: Entering Recovery Mode
1. While still on the Download Mode screen, press and hold **Power + Volume Up**.
2. As soon as the screen goes black, release the **Power** button but **keep holding Volume Up**.
3. Release the button once you see the TWRP logo.

### Step 3: Wiping Data (Clean Install)
1. From the TWRP main menu, go to **Wipe > Advanced Wipe**.
2. Select: `Dalvik / ART Cache`, `System`, `Cache`, and `Data` (Do not wipe Internal Storage).
3. Swipe the slider at the bottom to confirm.

### Step 4: Installing ROM and GApps
1. Connect the tablet to your PC and copy the `.zip` ROM and GApps files into the tablet's internal storage.
2. In TWRP, go to the **Install** menu.
3. Select the **LineageOS .zip** file and swipe to flash.
4. Once finished, go back and flash the **GApps .zip** file.
5. After both are installed, tap **Wipe Cache/Dalvik**, then tap **Reboot System**.

---

## Performance Optimization

To ensure smooth performance with 2GB of RAM, the following tweaks are highly recommended:

| Setting | Location | Value |
| **Animation Scales** | Developer Options | 0.5x or Off |
| **Background Process Limit** | Developer Options | At most 2 or 3 processes |
| **Monochrome Mode** | Simulate Color Space | Grayscale (Best for reading) |

### Recommended Apps:
* **Note Taking:** Squid (Excellent S-Pen pressure sensitivity).
* **E-Reading:** KOReader or Moon+ Reader.
* **Browser:** Via Browser (Ultra-lightweight and fast).
* **YouTube:** NewPipe (Ad-free and low RAM consumption).

---

## 📄 License & Credits
* Thanks to the **LineageOS Team** and **html6405** for their hard work.
* This documentation was prepared with the help of the community.
