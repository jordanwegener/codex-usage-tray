# Codex Usage Tray

A lightweight, native Windows app that puts your remaining ChatGPT/Codex usage in the system tray.

## Features

- Shows 5-hour and 7-day limits when they are available on your account.
- Adds a separate bar for time remaining until the next limit reset.
- Displays remaining usage and reset countdowns in the tray icon and hover tooltip.
- Choose a number circle or a bar icon: the bar fill is quota left, the text is reset time, and the tick marks time left.
- Optionally color the circle by pace: green means quota is lasting longer than time, while amber/red means it is burning faster. Hover for the gap in percentage points.
- Choose one or both limits, separate icons, and how often the icon alternates between usage and reset time.
- Customize tray icon colors and optionally start with Windows.
- Sign in through ChatGPT in your browser.

## Get started

1. Download `CodexUsageTray.exe` from the [latest release](https://github.com/jordanwegener/codex-usage-tray/releases/latest).
2. Run it and use the tray menu to sign in, refresh usage, or open settings.

Requires Windows 10 or 11, .NET Framework 4.8, and the Codex CLI (`codex`) on your `PATH`. Some account plans do not have a 5-hour limit; the app only shows limits returned for your account.

## Screenshots

The usage popup and tray settings, shown with sample data.

<img src="docs/screenshots/usage.png" alt="Usage popup showing 5-hour and 7-day allowances and a countdown to the next reset" width="290"> <img src="docs/screenshots/settings.png" alt="Usage popup with tray appearance and countdown settings expanded" width="290">

The tray can show remaining quota as a number or show reset time above a quota bar.

![Number circle and quota bar tray icons for the 5-hour and 7-day windows](docs/screenshots/tray-icons.png)

## Build from source

In PowerShell, run:

```powershell
.\build.ps1
```

The executable is written to `dist\CodexUsageTray.exe`. No SDK or package restore is required.

The app reads usage through the Codex CLI's local `app-server` protocol, which is experimental and may change. Sign-in uses the Codex browser flow; the app does not ask for your ChatGPT password.

Licensed under the [MIT License](LICENSE).
