<div align="center">
  <img src="resources/android/icon/drawable-xxxhdpi-icon.png" alt="Spend Wise logo" width="112" height="112">

  # Spend Wise

  **A focused, bilingual expense manager for simple day-to-day financial tracking.**

  Track money in and out, understand your balance at a glance, and turn your
  transaction history into polished, shareable reports.

  
</div>

---

## Overview

Spend Wise is a lightweight personal finance app built for Android with Apache
Cordova and React. It keeps transaction data on the device, supports both
English and Urdu, and provides a straightforward workflow for recording income
and expenses without the overhead of a full accounting suite.

The app is delivered as a compact single-page experience, with its interface,
styles, and application logic contained in `www/index.html`.

## Features

- **At-a-glance dashboard** — see total money in, total money out, and current
  net balance.
- **Transaction management** — create, review, filter, sort, edit, and delete
  income or expense entries.
- **Local-first storage** — transaction history is stored on-device with
  IndexedDB; preferences are retained with local storage.
- **Bilingual interface** — switch between English and Urdu, including
  right-to-left presentation where appropriate.
- **Voice-assisted entry** — dictate transaction details using native speech
  recognition, with browser speech recognition as a fallback.
- **Shareable image reports** — generate paginated weekly, monthly, or complete
  transaction reports, preview them, and share them through supported Android
  apps.
- **Light and dark themes** — choose the appearance that best fits your device
  and environment.
- **Built-in calculator** — perform quick calculations without leaving the app.
- **Profile-aware reports** — add organization and personal details to exported
  reports.
- **Offline-friendly use** — after initial setup, locally stored transactions
  and most core workflows remain available without a network connection.

## Tech stack

| Layer | Technology |
| --- | --- |
| Mobile runtime | Apache Cordova |
| Interface | React 18 and React DOM 18 |
| Styling | Responsive, themeable CSS |
| Persistence | IndexedDB and Web Storage |
| Report rendering | html2canvas |
| Native integrations | Speech recognition, file access, sharing, network status, splash screen, and status bar plugins |
| Target platform | Android |

## Quick start

### Prerequisites

Install the following before building the Android app:

- [Node.js and npm](https://nodejs.org/)
- [Apache Cordova CLI](https://cordova.apache.org/docs/en/latest/guide/cli/)
- A supported Java Development Kit
- [Android Studio](https://developer.android.com/studio), including the Android
  SDK and platform tools

### Run on Android

```bash
# Install the Cordova CLI if it is not already available
npm install --global cordova

# Restore the Android platform and configured plugins
cordova platform add android
cordova prepare android

# Confirm that the Android toolchain is ready
cordova requirements android

# Launch on a connected device or emulator
cordova run android
```

To create a distributable build instead, run:

```bash
cordova build android
```

> [!NOTE]
> This repository uses Cordova's legacy `config.xml` declarations and does not
> currently include a `package.json`. The configured plugins are restored from
> `config.xml` when the platform is prepared.

### Preview in a browser

For UI development, start Cordova's local server:

```bash
cordova serve
```

Then open the address printed by the CLI. Native functionality such as file
sharing and Cordova speech recognition requires an Android device or emulator.
The app loads React, React DOM, and html2canvas from public CDNs, so an internet
connection is required to load those dependencies.

## How it works

1. Choose English or Urdu and complete the initial profile setup.
2. Select **In** for income or **Out** for an expense.
3. Enter the amount and description, manually or with voice input.
4. Review totals on the dashboard and manage entries from the transaction view.
5. Generate a weekly, monthly, or full image report when you need to share a
   summary.

## Project structure

```text
SpendWiseApp/
├── config.xml                 # Cordova metadata, Android preferences, and plugins
├── resources/
│   └── android/
│       ├── icon/              # Launcher icons for Android densities
│       └── splash/            # Android splash artwork
└── www/
    └── index.html             # React UI, styles, storage, and application logic
```

## Native integrations

The Cordova configuration includes the following integrations:

| Plugin | Purpose |
| --- | --- |
| `cordova-plugin-statusbar` | Native status bar appearance |
| `cordova-plugin-splashscreen` | App launch experience |
| `cordova-plugin-network-information` | Connectivity awareness |
| `cordova-plugin-speechrecognition` | Voice-to-text descriptions |
| `cordova-plugin-file` | Temporary report-file handling |
| `cordova-plugin-x-socialsharing` | Android share sheet integration |
| `cordova-plugin-device` | Device runtime information |

Microphone access is requested only for voice input. Sharing and file access are
used when the user chooses to export or share a generated report.

## Data and privacy

Spend Wise stores financial records locally in the device's IndexedDB database.
Organization name, personal name, language, theme, and onboarding preferences
are stored locally as app settings. The app does not define a remote account or
cloud synchronization service.

When a report is shared, the selected third-party app handles the outgoing
content under its own privacy policy. Temporary report files are removed after
the sharing flow completes or fails.

> [!IMPORTANT]
> Clearing the app's data or uninstalling the app may permanently remove locally
> stored transactions. Export any records you need to retain before doing so.

## Development notes

- The application currently uses a single-file architecture. Keep changes to
  markup, styles, and behavior coordinated within `www/index.html`.
- Test native plugin behavior on a physical Android device whenever possible.
- Verify both English and Urdu layouts after changing copy or responsive styles.
- Exercise report generation with enough transactions to cover multi-page
  output.

## Roadmap ideas

- Add a reproducible npm manifest and lockfile.
- Bundle front-end dependencies for fully offline startup.
- Split the interface into maintainable React modules.
- Add automated tests for transaction calculations and persistence.
- Add encrypted backup and restore options.

---

<div align="center">
  Built by <strong>TRONEX</strong> · Package ID <code>com.tronex.spendwise</code>
</div>
