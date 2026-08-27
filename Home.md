# Welcome to the NeverLate Wiki ✈️

Welcome to the official documentation and wiki for **NeverLate**, an automated SMS scheduling application developed by **Axonavis Labs**.

---

## 📌 Quick Sitemap

1. [Overview & Features](#-overview--features)
2. [User Guide: How to Schedule SMS](#-user-guide-how-to-schedule-sms)
3. [Global Country Code & Phone Validation Rules](#-global-country-code--phone-validation-rules)
4. [iOS 3D Wheel Picker Component](#-ios-3d-wheel-picker-component)
5. [Architecture & Technical Specifications](#-architecture--technical-specifications)
6. [Building from Source](#-building-from-source)
7. [Support & Contact](#-support--contact)

---

## 🌟 Overview & Features

NeverLate allows Android users to schedule SMS messages for automated dispatch at specific dates, hours, minutes, and seconds.

- **100% On-Device Local Engine**: Uses native Android `AlarmManager` with exact wake locks. No data ever leaves your device.
- **48+ World Country Codes**: Strict phone number digit validation (e.g. 10 digits for India/USA, 9 or 10 digits for UK).
- **Custom Country Code Auto-Detection**: Type any custom country code (e.g. `+351`) under the `Other` option to auto-match built-in countries.
- **iOS-Style 3D Wheel Drum Picker**: Smooth snap-to-center drum scroll wheel for Hours, Minutes, and Seconds with tactile haptic tick feedback.
- **Gradient Theme**: Lime Yellow-Green (`#A3E635`) to Green (`#16A34A`) visual identity.

---

## 📱 User Guide: How to Schedule SMS

### Step 1: Open Schedule Dialog
Tap the **`✈️ New SMS`** floating action button at the bottom right of the Home screen.

### Step 2: Enter Recipient Details
1. **Recipient Name**: Enter an optional contact name (e.g., *Raghu*).
2. **Country Code**: Select your country from the 48+ country dropdown list.
   - *Using Custom Codes*: Select `🌐 Other (Custom)` and type your country code (e.g. `+351`). If your entered code matches a supported country, the app auto-switches to it instantly.
3. **Phone Number**: Type recipient phone number digits. Strict numerical validation will check if the digit count matches the selected country.

### Step 3: Pick Date & Time
1. **Select Date**: Tap to open the calendar date picker.
2. **Select Time**: Scroll the 3D wheel drums for **Hours**, **Minutes**, and **Seconds**. Enjoy tactile haptic ticks as each number passes.

### Step 4: SMS Content & Dispatch
Type your message content and tap **`Schedule SMS`**. Your SMS is now queued under the **Upcoming** tab and scheduled in system `AlarmManager`.

---

## 🌐 Global Country Code & Phone Validation Rules

NeverLate enforces strict numeric validation across 48 world countries:

| Country | Code | Expected Phone Digits |
| ------- | ---- | --------------------- |
| 🇮🇳 India | `+91` | Exactly 10 digits |
| 🇺🇸 USA / Canada | `+1` | Exactly 10 digits |
| 🇬🇧 United Kingdom | `+44` | 9 or 10 digits (supports old & new numbers) |
| 🇦🇺 Australia | `+61` | Exactly 9 digits |
| 🇦🇪 UAE | `+971` | Exactly 9 digits |
| 🇸🇬 Singapore | `+65` | Exactly 8 digits |
| 🇩🇪 Germany | `+49` | 10 or 11 digits |
| 🇫🇷 France | `+33` | Exactly 9 digits |
| 🇧🇷 Brazil | `+55` | 10 or 11 digits |
| 🇯🇵 Japan | `+81` | 9 or 10 digits |
| 🇰🇷 South Korea | `+82` | Exactly 10 digits |
| 🇸🇦 Saudi Arabia | `+966` | Exactly 9 digits |
| 🇿🇦 South Africa | `+27` | Exactly 9 digits |
| 🇳🇬 Nigeria | `+234` | Exactly 10 digits |
| 🇵🇰 Pakistan | `+92` | Exactly 10 digits |
| 🇧🇩 Bangladesh | `+880` | Exactly 10 digits |
| 🇵🇭 Philippines | `+63` | Exactly 10 digits |
| 🇲🇾 Malaysia | `+60` | 9 or 10 digits |
| 🇹🇭 Thailand | `+66` | Exactly 9 digits |
| 🇪🇬 Egypt | `+20` | Exactly 10 digits |
| 🇰🇪 Kenya | `+254` | Exactly 9 digits |
| 🇶🇦 Qatar | `+974` | Exactly 8 digits |
| 🇰🇼 Kuwait | `+965` | Exactly 8 digits |
| 🇴🇲 Oman | `+968` | Exactly 8 digits |
| 🇧🇭 Bahrain | `+973` | Exactly 8 digits |
| 🇳🇵 Nepal | `+977` | Exactly 10 digits |
| 🇱🇰 Sri Lanka | `+94` | Exactly 9 digits |
| 🇳🇿 New Zealand | `+64` | Exactly 9 digits |
| 🇮🇪 Ireland | `+353` | Exactly 9 digits |
| 🇪🇸 Spain | `+34` | Exactly 9 digits |
| 🇵🇹 Portugal | `+351` | Exactly 9 digits |
| 🇳🇱 Netherlands | `+31` | Exactly 9 digits |
| 🇸🇪 Sweden | `+46` | Exactly 9 digits |
| 🇳🇴 Norway | `+47` | Exactly 8 digits |
| 🇩🇰 Denmark | `+45` | Exactly 8 digits |
| 🇫🇮 Finland | `+358` | Exactly 9 digits |
| 🇵🇱 Poland | `+48` | Exactly 9 digits |
| 🇷🇺 Russia / Kazakhstan | `+7` | Exactly 10 digits |
| 🇹🇷 Turkey | `+90` | Exactly 10 digits |
| 🇮🇷 Iran | `+98` | Exactly 10 digits |
| 🇮🇶 Iraq | `+964` | Exactly 10 digits |
| 🇦🇷 Argentina | `+54` | 10 or 11 digits |
| 🇲🇽 Mexico | `+52` | Exactly 10 digits |
| 🇮🇩 Indonesia | `+62` | 9 to 12 digits |
| 🇮🇹 Italy | `+39` | 9 to 11 digits |
| 🇨🇳 China | `+86` | 10 or 11 digits |
| 🇮🇱 Israel | `+972` | 8 or 9 digits |
| 🇻🇳 Vietnam | `+84` | 9 or 10 digits |
| 🌐 Other (Custom) | Any | 7 to 15 digits |

---

## 🎡 iOS 3D Wheel Picker Component

The app and web companion feature an **iOS 3D Wheel Drum Picker** for time selection:

- **Center Highlight Bar**: Distinct translucent green selection highlight across the active center row.
- **3D Cylindrical Visual Fade**: Subtle top and bottom gradient masks creating a cylindrical drum effect.
- **Haptic Tick Feedback**: Triggers Android `CLOCK_TICK` haptics (or Web Haptic Vibrations) on every scroll step.

---

## 🛠️ Architecture & Technical Specifications

- **Language**: Java 17
- **Min SDK**: API 24 (Android 7.0 Nougat)
- **Target SDK**: API 34 (Android 14)
- **Background Scheduling**: `AlarmManager` exact alarms with `PendingIntent` broadcasts to `SmsSchedulerReceiver`.
- **Reboot Persistence**: `BootReceiver` listens to `android.intent.action.BOOT_COMPLETED` and automatically restores all scheduled pending alarms on device startup.

---
## 🛠️ Help, Support & Troubleshooting
### 1. SMS Not Sending at Exact Time?
If your phone uses aggressive background battery optimization (e.g. Xiaomi MIUI, Samsung One UI, OnePlus OxygenOS, Huawei):
1. Go to your phone's **Settings → Apps → NeverLate**.
2. Tap **Battery / Battery Saver** and select **"No Restrictions" / "Unrestricted"**.
3. Ensure **Alarms & Reminders** permission (`SCHEDULE_EXACT_ALARM`) is allowed.
### 2. Required Permissions
Ensure the following permissions are granted when prompted:
- **`SEND_SMS`**: Necessary to dispatch your scheduled SMS via your mobile carrier.
- **`POST_NOTIFICATIONS`**: Displays a confirmation notification when an SMS is automatically dispatched.
### 3. Dual SIM Support
NeverLate dispatches scheduled messages through your device's active **Default SIM card for SMS** configured in your phone's SIM Manager settings.
---
## ❓ Frequently Asked Questions (FAQ)
#### Q1: Does NeverLate require an internet connection?
**No.** NeverLate is 100% offline and processes all alarms and SMS dispatches locally on your phone.
#### Q2: Are my recipient numbers or message contents uploaded anywhere?
**No.** NeverLate stores zero data in the cloud. All scheduled messages stay in your phone's private local storage.
#### Q3: What happens if my phone is switched off when a message is due?
NeverLate registers a `BOOT_COMPLETED` receiver. When you turn your phone back on, the app automatically checks for pending scheduled messages and dispatches them immediately.
---
## 🛡️ Security Policy & Privacy Commitment
### Local Privacy Architecture
1. **100% On-Device Storage**: All scheduled SMS messages, recipient numbers, and timestamps stay strictly inside local app database.
2. **Zero Third-Party Tracking**: No analytics, no ads, and no external tracking.
### Reporting Security Vulnerabilities
If you discover a security issue, please contact us privately:
- 📧 **Security Email**: [axonavislabs@gmail.com](mailto:axonavislabs@gmail.com)
- **Response Commitment**: Acknowledgement within 48 hours.
---
## ⚙️ Building & Running
### Prerequisites:
- Android SDK (API Level 34)
- JDK 17
### Command Line Build:
```powershell
cd android-app
.\gradlew.bat assembleDebug bundleDebug
