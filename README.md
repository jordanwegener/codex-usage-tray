# Codex Usage Tray

A lightweight, native Windows app that puts your remaining ChatGPT/Codex usage in the system tray.

I built this because I kept wondering whether I could use more Codex this week or needed to slow down to avoid running out before the weekly reset. The tray shows how much quota and time you have left, so you can see whether you're on pace and adjust as you go.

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

### Colour by usage pace

Choose **Number circle** and turn on **Color circle by usage pace** in the tray settings. Both examples below are halfway to the weekly reset. The green circle has 80% of its quota left and is ahead of pace. The red circle has 10% left and is behind pace. A smaller shortfall shows as amber.

![Enlarged weekly tray icons showing a green 80 circle with a tooltip reading ahead 30pp, and a red 10 circle with a tooltip reading behind 40pp](docs/screenshots/pace-comparison.png)

### Usage popup and tray settings

The usage popup and tray settings, shown with sample data.

<img src="docs/screenshots/usage.png" alt="Usage popup showing 5-hour and 7-day allowances and a countdown to the next reset" width="290"> <img src="docs/screenshots/settings.png" alt="Usage popup with tray appearance and countdown settings expanded" width="290">

From left to right, the tray previews show number circles, circles coloured by usage pace, and quota bars at tray icon size.

![Three pairs of 5-hour and 7-day tray icons showing plain number circles, green and red pace-coloured circles, and quota bars with reset countdowns](docs/screenshots/tray-icons.png)

## Build from source

In PowerShell, run:

```powershell
.\build.ps1
```

The executable is written to `dist\CodexUsageTray.exe`. No SDK or package restore is required.

The app reads usage through the Codex CLI's local `app-server` protocol, which is experimental and may change. Sign-in uses the Codex browser flow; the app does not ask for your ChatGPT password.

Licensed under the [MIT License](LICENSE).
