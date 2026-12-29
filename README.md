# WA Business Auto Save

![Cover illustration](images/cover.png)

An Android app for small businesses. When a new customer writes on WhatsApp Business, the app saves them as a numbered contact ("Customer 1", "Customer 2" and so on).

## Features

- Detects unsaved senders from WhatsApp Business notifications
- Saves the phone number in international format
- Handles customers who hide their number behind a username
- Skips group chats and people who are already saved

## Engineering highlights

- **Privacy:** it reads the sender's name or number, never saves or logs the message text, and does not request internet access.
- **Careful parsing:** WhatsApp wraps numbers in invisible direction characters, which are removed before the number is checked.
- **Unit tests** cover the phone number and username rules.

## Built with

Kotlin · Android SDK (Android 7+) · NotificationListenerService · Contacts Provider · JUnit

---
The source code is private. This page presents the project. It is not affiliated with WhatsApp or Meta.
