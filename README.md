<p align="center"><img src="images/cover.png" alt="Illustration of a chat becoming a saved contact" width="720"></p>

<h1 align="center">WA Business Auto Save</h1>

<p align="center">Saves new WhatsApp Business customers as contacts from their notifications.</p>

<p align="center">
<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white">
<img alt="Android 7+" src="https://img.shields.io/badge/Android-7%2B-3DDC84?logo=android&logoColor=white">
<img alt="JUnit" src="https://img.shields.io/badge/Tested_with-JUnit-25A162">
</p>

## Overview

Small shops receive orders from many unknown numbers. Saving each one by hand takes time, and unsaved customers are easy to lose.

This app notices when an unsaved customer writes and adds them to the phone's contacts as "Customer 1", "Customer 2" and so on. After a short setup, the owner does not need to open it again.

## Features

- Saves new senders in the background
- Continues the customer numbering automatically
- Supports customers who hide their number behind a username
- Skips group chats and customers who are already saved
- Checks messages that were waiting before the app started
- Shows how many customers are saved and what is still missing in the setup

## How it works

```mermaid
flowchart TD
    N[New notification] --> W{From WhatsApp Business?}
    W -- No --> X[Ignore]
    W -- Yes --> G{Group chat?}
    G -- Yes --> X
    G -- No --> P{What is the sender?}
    P -- Phone number --> C{Already saved?}
    P -- Username --> C
    P -- Contact name --> X
    C -- Yes --> X
    C -- No --> S[Save as Customer N]
```

## Engineering challenges

**Reading a sender correctly.** WhatsApp adds invisible direction marks around numbers and sometimes extra text after them. The app cleans the text and accepts it only if the number is the whole sender label.

| Sender shown by WhatsApp | Result |
|---|---|
| `+90 555 123 45 67` | Saved as `+905551234567` |
| `+90 555 123 45 67 (2 messages)` | Saved as `+905551234567` |
| `+90 555 123 45 67 ~Ali` | Saved as `+905551234567` |
| `@shop.ali_2` | Saved by username |
| `Order #123456789` | Ignored |
| `12-11-2026` | Ignored |

*These examples come from the unit tests.*

**Customers without a visible number.** For username accounts, the app stores WhatsApp's internal ID when Android provides it, so a customer is recognised after changing their username.

**Avoiding duplicates.** A new contact may take a moment to appear in searches. The app also remembers who it saved in the current session.

## Privacy

- The message text is never saved or logged.
- The app does not request internet access, so it has no way to upload contacts.
- It asks for two things only: contacts and notification access.

## Good to know

Android shows no notification while a chat is open on the screen. In that case, the customer is saved with their next message.

## Technology

Kotlin · Android SDK · NotificationListenerService · Contacts Provider · Material Components · JUnit

---

<sub>The source code is private. I can walk through it in an interview. Not affiliated with WhatsApp or Meta. © 2026 Ahmed Bakroon. All rights reserved.</sub>
