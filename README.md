# WhatsApp Business Bulk Sender (Android APK)

An Android application for sending personalized bulk messages, updates, and media to customers via **WhatsApp Business** directly from your mobile device.

![Platform](https://img.shields.io/badge/platform-Android-green.svg)
![Android Version](https://img.shields.io/badge/Android-8.0%2B-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## Features

- **Contact Import:** Import recipient lists directly from CSV/Excel files or your phone contacts.
- **Personalized Messages:** Insert dynamic placeholders (such as `{name}`) to customize each message automatically.
- **Media Support:** Attach images, PDFs, or catalogs to your bulk campaigns.
- **Smart Delay:** Configurable time intervals between messages to reduce the risk of account restrictions.
- **Campaign History:** Track sent, pending, and failed messages in one place.

## Screenshots

| Home Screen | Campaign Setup |
| :---: | :---: |
| ![Home](screenshots/home.png) | ![Campaign](screenshots/campaign.png) |

## Requirements

- **Android 8.0 (Oreo)** or higher
- **WhatsApp Business** installed and logged in on the device
- Active internet connection

## Download & Installation

1. Go to the [**Releases**](../../releases) section of this repository.
2. Download the latest `.apk` file (e.g., `WhatsAppBulkSender-v1.0.0.apk`).
3. On your Android device, open the downloaded file.
4. If prompted, enable **Install from Unknown Sources** for your browser or file manager in **Settings > Security**.
5. Tap **Install** and open the app.

## Required Permissions

To function properly, the app requires the following permissions:

- **Storage / Files:** To import CSV/Excel contact lists and attach media files.
- **Contacts:** *(Optional)* To select recipients directly from your phonebook.
- **Accessibility Service:** *(If using UI automation)* Required to automate message sending inside WhatsApp Business.

## Usage

1. Open the app and grant the required permissions.
2. Tap **Import Contacts** and select your `.csv` file (ensure phone numbers include the country code, e.g., `919876543210`).
3. Compose your message and attach any media if needed.
4. Set a safe delay interval (recommended: **5–10 seconds** per message).
5. Tap **Start Campaign** and keep the screen awake while sending.

## Disclaimer

- Use this app responsibly and only message contacts
