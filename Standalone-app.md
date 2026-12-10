> [!WARNING]
> **Use it at your own risk.** This is an unofficial fan project. EA, Codemasters, the WRC and SimHub did not make it and do not endorse it.
>
> The app reads RaceNet with your own EA sign-in, the same way the racenet.com site does. EA's terms don't cover tools like this, so any trouble with your EA account is yours to deal with. EA can also change RaceNet at any time, and the app can stop working without warning.

> [!NOTE]
> The standalone app shipped for the first time in `v1.3.0` as an early build. It is not code-signed and has no installer yet, so Windows SmartScreen may ask before running it the first time.

The standalone app is a Windows program that serves the WRC rival tower to Streamlabs Desktop or OBS without SimHub. It reads telemetry straight from EA Sports WRC, fetches your rivals' split times from RaceNet, and serves the same overlay web page on your PC. Nothing appears on your own game screen.

To see what the numbers, colours and rows on the tower mean, read [What the tower shows](What-the-tower-shows).

## Standalone app or SimHub plugin

Both hosts serve the exact same tower on stream, and both are released together. Pick the one that fits how you already race.

- Use the standalone app if you do not run SimHub, or if you want a single `.exe` with nothing to copy into another program. It switches on EA Sports WRC telemetry with one click and includes a live actual-size preview inside its Appearance tab.
- Use the SimHub plugin if you already keep SimHub open for dashboards or bass shakers and want one less window running. The plugin also adds a SimHub action so you can toggle the tower on and off from a wheel button or keyboard key. The standalone app has no hotkey or wheel-button binding.

### Having both installed on one PC

You can install both and switch between them whenever you want. Only one runs the tower at a time, and the standalone app always wins.

When you start the standalone app while SimHub is open, the SimHub plugin stands down within a few seconds. While the app runs, the plugin serves no page, follows no stages and locks its controls in SimHub. When you close the standalone app, the plugin takes the tower back within a few seconds.

Both hosts share your settings, your RaceNet sign-in, and the browser source port, so Streamlabs Desktop and OBS keep working across a hand-over without changing the URL. Signing out in one host signs out both. On the first start of the standalone app, if no shared settings file exists yet, it copies your existing plugin settings from SimHub automatically.

If a hand-over happens in the middle of a stage, the host taking over waits until the next stage before showing the tower.

## The window, tray icon and closing

The window opens where you left it last time, with three tabs across the top: **Dashboard**, **Appearance** and **More**. The app does not add itself to Windows startup, so start it before you race.

### Light and dark mode

The window follows Windows' light or dark mode by default. To switch it yourself, click the moon or sun icon in the top-right title bar, just left of the minimise button. The app remembers your choice. Clicking back to the mode Windows itself uses returns the app to following Windows.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-theme-switch.png" width="700" alt="The light and dark mode switch in the top-right corner of the title bar">

### Minimising to the tray

Minimising the window takes it off the taskbar and puts an icon in the Windows notification area next to the clock. The app keeps serving the tower while it sits there. The first time you minimise, Windows shows a one-time notice saying "WRC rival tower is still running".

Left-click the tray icon to bring the window back. Starting `WrcRivalOverlay.exe` a second time also brings the open or minimised window to the front instead of starting a second copy.

Right-click the tray icon to open its menu:

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-tray-menu.png" width="140" alt="The tray icon right-click menu showing the status headline, Open, Tower on and Exit">

- The top line shows the current status headline with a coloured dot. It is for reading only.
- **Open** brings the window back.
- **Tower on** switches the tower on or off on stream without opening the window.
- **Exit** closes the app after asking to confirm.

Hovering over the tray icon shows `WRC rival tower:` followed by the current status headline.

### Closing the app

Clicking **X** on the window, pressing `Alt+F4`, or choosing **Exit** in the tray menu always opens a confirmation window titled **Exit WRC rival tower?** with the line "The app stops serving the tower." Click **Exit** to stop the app, or **Cancel** to keep it running.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-exit-dialog.png" width="340" alt="The Exit WRC rival tower confirmation window with Exit and Cancel buttons">

When Windows shuts down or you sign out of Windows, the app saves your settings and closes without asking.

## Pages in this guide

1. [Install and set up the standalone app](Standalone-app-Install) covers requirements, downloading, signing in to RaceNet and switching on game telemetry.
2. [Add the tower to your stream](Add-the-tower-to-your-stream) walks through adding the browser source in Streamlabs Desktop or OBS and testing it.
3. [Dashboard](Standalone-app-Dashboard) explains the status row, club and Time Trial choices, ready check and live picture.
4. [Appearance](Standalone-app-Appearance) covers rivals, finish behaviour, rally standings, layout, colours, text sizes and the local preview.
5. [More](Standalone-app-More) covers the Time Trial switch, the web server port, saving test data, logs and version details.
6. [Updating and removing](Standalone-app-Updating-and-removing) shows how to update `WrcRivalOverlay.exe` and how to remove the app cleanly.
7. [Troubleshooting](Standalone-app-Troubleshooting) helps fix common problems and explains how to send logs with a bug report.
