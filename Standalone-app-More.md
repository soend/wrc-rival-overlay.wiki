The **More** tab holds the Time Trial master switch, the local web server port, data-saving tools for diagnostics, a shortcut to the app's logs, and version details.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-more.png" width="700" alt="The More tab showing Time Trial, Advanced and About sections">

## Time Trial

**Time Trial tower** defaults to on. Turn it off if you only want the tower to show during club rallies and stay hidden in Time Trial runs. Changes take effect from the next run.

While **Time Trial tower** is on, the **Dashboard** tab shows the **Driving a Time Trial?** card where you pick **Dry** or **Wet** and **Friends** or **All players**. Turning **Time Trial tower** off hides that card on the Dashboard.

## Advanced

These settings are for port conflicts, troubleshooting and reporting bugs. Most drivers never need to change them.

| Setting | Default | Notes |
| --- | --- | --- |
| **Port** | `8889` | Local web server port, `1024` to `65535`. Press Enter or click outside the box to apply. |
| **Save RaceNet data** | Off | Saves every RaceNet response to disk for a bug report. Click **Open folder** to view `%LOCALAPPDATA%\WrcRivalOverlay\racenet-saves`. |
| **Save telemetry** | Off | Saves every raw UDP telemetry packet the game sends to `%LOCALAPPDATA%\WrcRivalOverlay\telemetry-saves`. Click **Open folder** to view the files. |
| **Log** | Always on | Daily app logs, kept for 7 days in `%LOCALAPPDATA%\WrcRivalOverlay\logs`. Click **Open log folder** to open them in File Explorer. |

### Changing the web server port

Change **Port** only if another program already uses `8889` and the Dashboard status row tells you another program is serving on it. When you press Enter or click out of the box, the app tries the new port immediately. Update the URL in your Streamlabs Desktop or OBS browser source to match the new **Browser source address** shown on the [Dashboard](Standalone-app-Dashboard) tab.

Because the standalone app and the SimHub plugin share their settings file, changing **Port** here changes it for both hosts.

### Save RaceNet data and Save telemetry

Leave both switches off during normal driving. Turn them on only when asked to for a bug report.

- **Save RaceNet data** records raw RaceNet answers and checks after each club stage whether your split times on RaceNet match the game's telemetry. These files contain real driver names from your clubs, so do not post them publicly.
- **Save telemetry** is only in the standalone app. It writes one `.txt` file per run of the app containing timestamps and raw packet bytes. Telemetry packets hold no player names or account IDs.

### Log

The app writes one log file per day, named like `2026-12-10.log`, and deletes files older than 7 days automatically. Log files never contain your RaceNet token or player name. Click **Open log folder** whenever you need to attach a log to a bug report.

## About

The **About** card has links that open in your web browser: **the project's GitHub page**, **the Issues page**, **MIT License** and **SIL Open Font License** for the Titillium Web overlay font.

At the bottom sits the installed version line, such as `Installed version v1.3.0, built from commit ...`. Include this line when reporting a problem on GitHub.
