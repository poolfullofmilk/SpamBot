# SpamBot

| Idle | Sending |
|---|---|
| ![Idle](Screenshots/Idle.png) | ![Sending](Screenshots/Sending.png) |

## Features
- Types your message and presses Enter in whatever window has focus, again and again
- Sends 1 to 100 messages a second, for up to a minute
- Counts down 3 seconds so you can click the right window, then shows its progress

## Quick start
1. Download the exe from the [latest release](https://github.com/poolfullofmilk/SpamBot/releases/latest)
2. Type your message, set the speed and duration, then press Start
3. Click the window to send to within 3 seconds

## ⚠️ Important
- Windows blocks the keys when the focused app runs as administrator
- Windows may warn on the first run since the app is not signed: More info, then Run anyway

## Technical details
- .NET 10, WPF and WPF-UI in one self-contained exe
- MIT, see [LICENSE.txt](LICENSE.txt)
