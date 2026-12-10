## Update notifications

Release builds of WRC rival tower check GitHub for a newer release when the app starts and every 12 hours while it runs. Nothing downloads or installs by itself.

When a newer version is out:

- A banner appears at the top of the **Dashboard** tab reading `WRC rival tower v<version> is out.` with an **Open the download page** link.
- Windows shows a one-time notification reading `WRC rival tower v<version> is out`. Clicking it opens the release page in your browser.

Both the standalone app and the SimHub plugin share the record of which release has already been notified, so each new version notifies you once across both hosts.

## Updating the standalone app

Your settings, RaceNet sign-in, logs and cached data all live in `%LOCALAPPDATA%\WrcRivalOverlay`, separate from `WrcRivalOverlay.exe`. Replacing the `.exe` keeps everything.

1. Open the [latest release page](https://github.com/soend/wrc-rival-overlay/releases/latest) or click **Open the download page** in the update banner.
2. Under **Assets**, download `WrcRivalOverlay-Standalone-v<version>.zip`.
3. Exit WRC rival tower completely. Click **X** on the window or right-click the tray icon and choose **Exit**, then confirm **Exit** in the confirmation window.
4. Open the zip and extract the new `WrcRivalOverlay.exe` over your old `WrcRivalOverlay.exe`, choosing **Replace the file in the destination** when Windows asks.
5. Start the new `WrcRivalOverlay.exe`.

On its first start, the new version unpacks its updated support files into `%LOCALAPPDATA%\WrcRivalOverlay\lib` and deletes the old build's folder automatically. Windows SmartScreen may ask you to confirm **More info** and **Run anyway** again for the new `.exe`.

## Removing the standalone app

You can remove the standalone app in a couple of minutes. If you plan to keep using the SimHub plugin, skip step 2 and step 5 so you do not erase the plugin's RaceNet sign-in and settings.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard-remove.png" width="700" alt="The ready check card on the Dashboard tab with Sign out and Remove from the game's config highlighted">

1. On the **Dashboard** tab, click **Remove from the game's config** on the **Game telemetry** line. This deletes the app's two entries from EA Sports WRC's `config.json` and removes `udp\rivaltower.json`. Other tools' entries stay untouched.
2. If you want to remove your RaceNet token and saved login too, click **Sign out** on the **RaceNet** line. Do not click **Sign out** if you still want the SimHub plugin to stay signed in.
3. Exit the app completely and confirm **Exit**.
4. Delete `WrcRivalOverlay.exe` and any desktop or taskbar shortcuts you created for it.
5. If you do not use the SimHub plugin and also want to remove all saved settings, logs and unpacked support files, paste `%LOCALAPPDATA%` into File Explorer's address bar and delete the `WrcRivalOverlay` folder.

The one-time backup file `config.rivaltower-backup.json` in `Documents\My Games\WRC\telemetry` is left behind in case you ever want to compare or restore your original game config. You can delete it safely once the game starts normally.

Finally, remove the rival tower Browser Source from your Streamlabs Desktop or OBS scenes if you no longer need it.
