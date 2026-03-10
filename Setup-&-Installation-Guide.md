# Installation Guide

This guide explains how to set up and run the **Gathr Mobile Application** locally.

Currently, the mobile app is connected to a **hosted backend instance running on Railway**, and the backend endpoint is **hardcoded in the application configuration**.

---

# Mobile App Setup

Follow the steps below to run the mobile application locally.

#### 1. Fork the Repository

Fork the project repository to your GitHub account.

Click **Fork** on the repository page.

#### 2. Clone the Repository

Clone your forked repository to your local machine.

```bash
git clone https://github.com/YOUR-USERNAME/gathr.git
```

Navigate into the project directory:

```bash
cd gathr
```

#### 3. Open the Project in Android Studio

1. Launch **Android Studio**
2. Click **Open**
3. Select the cloned `gathr` project folder
4. Wait for Gradle to sync the project

Android Studio will automatically download the required dependencies.

#### 4. Configure an Android Device

To run the application you will need either:

- A **physical Android device** (recommended for BLE and NFC testing)
- An **Android emulator**

> ⚠️ BLE discovery and NFC interactions require a **physical device with Bluetooth and NFC support**.


#### 5. Build the Project

From Android Studio:

```
Build → Make Project
```

Or using Gradle:

```bash
./gradlew build
```


#### 6. Run the Application

Run the app from Android Studio:

```
Run → Run 'app'
```

Or using Gradle:

```bash
./gradlew installDebug
```

This will install the application on the connected device or emulator.

---

# Required Permissions

When running the application for the first time, make sure the following permissions are granted:

- Bluetooth
- Bluetooth Scanning
- Location (required for BLE scanning)
- NFC access

These permissions are required for **attendee discovery and event check-ins**.

---

# Backend Configuration

The current version of the mobile application is connected to a **hosted backend instance running on Railway**.

The backend API endpoint is **hardcoded in the application configuration** for demo purposes.

Because of this:

- No backend setup is required to run the mobile app.
- The application will automatically communicate with the hosted backend.

---

# Backend Setup Guide 



```
Backend Setup Guide
(To be added)
```

---

### Notes

- BLE discovery only works when the user explicitly enables it inside the app.
- NFC check-ins require physical NFC tags to test the full flow.
- The project was developed during a hackathon and some components may still be experimental.