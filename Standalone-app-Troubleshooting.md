Most problems show up right away in the coloured status row or the four ready-check lines on the [Dashboard](Standalone-app-Dashboard) tab. Check those first before changing anything in Streamlabs Desktop, OBS or the game.

## The app will not start

### Windows SmartScreen warning

Because `WrcRivalOverlay.exe` is not code-signed yet, Windows Defender SmartScreen may show "Windows protected your PC" on first start or after an update. Click **More info**, then **Run anyway**.

### Error about unpacking files

On startup, `WrcRivalOverlay.exe` unpacks its support files into `%LOCALAPPDATA%\WrcRivalOverlay\lib`. If antivirus software or folder permissions block that folder, the app shows an error box naming the folder and closes. Allow the app through your antivirus software, check that `%LOCALAPPDATA%\WrcRivalOverlay` is writable, and start `WrcRivalOverlay.exe` again.

### Clicking the exe does nothing

Only one copy of the standalone app runs at a time. If it is already running in the tray next to the clock, starting `WrcRivalOverlay.exe` again brings the existing window to the front instead of launching a second copy. If the earlier copy was started as administrator and the second click is not, Windows may block bringing it forward; open it from the tray icon instead.

## Sign-in problems

### Sign-in window will not open, or live pictures show a WebView2 error

Both the **Sign in to RaceNet** window and the live tower pictures on **Dashboard** and **Appearance** need Microsoft's WebView2 runtime.

- On Windows 10, download and install the Evergreen WebView2 runtime from [Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703), then restart the app.
- If the live picture says `The live picture stopped because its browser closed. It comes back when the app starts again.`, exit the app and start it again.

### Sign-in is stuck or keeps asking to sign in again

1. Exit WRC rival tower completely. If SimHub is running with the plugin enabled, close SimHub too.
2. Paste `%LOCALAPPDATA%\WrcRivalOverlay` into File Explorer's address bar and press Enter.
3. Delete `signin.dat` and the `browser` folder. Leave `settings.json` and `app.json` alone so you keep your settings.
4. Start WRC rival tower and click **Sign in to RaceNet** again.

## Telemetry and game detection problems

### Status row says Start the game once

EA Sports WRC creates `Documents\My Games\WRC\telemetry` and `config.json` the first time it launches. Start EA Sports WRC once, wait until it reaches the main menu, then come back to WRC rival tower. The app rechecks automatically every few seconds.

### Status row says Restart the game to switch telemetry on

EA Sports WRC reads `config.json` only when it starts. Quit EA Sports WRC completely and launch it again. As soon as the game restarts or sends its first telemetry packet, the warning clears.

### Status row says Another program uses port 20888

Another program or another enabled entry in EA Sports WRC's `config.json` is using that UDP port. Click **Move to a free port** in the status row. The app picks the next free port and updates `config.json`. If the game is running, restart it afterwards.

### Status row says The game's telemetry config is damaged

The app found `Documents\My Games\WRC\telemetry\config.json`, but it is not valid JSON or is missing its `udp.packets` list. The app changes nothing when the file is damaged.

- If `config.rivaltower-backup.json` is in that same folder, you can copy it over `config.json` to restore what was there before the app's first edit.
- Otherwise, fix the syntax error in `config.json` or delete `config.json` and launch EA Sports WRC once so the game creates a fresh one, then click **Switch telemetry on** again.

### Status row says The app could not change the game's config. See the log.

Another program may have `config.json` locked, or OneDrive or folder permissions may be blocking writes. Wait a moment and click the button again, or open the log folder on the [More](Standalone-app-More) tab to see the exact file error.

### Tower stays hidden during a stage

Check these in order:

1. Check **Game telemetry** on the **Dashboard** tab. It should show a green tick and `Switched on, port ...`. If another telemetry tool or a game update removed the entries, click **Switch telemetry on** and restart EA Sports WRC.
2. Check **Tower on** on the **Dashboard** tab. If it is off, turn it back on.
3. Check the status row headline on the **Dashboard** tab.
   - If it reads **No matching club rally**, open the **Driving a club rally?** dropdown and make sure it is set to **Any of my clubs** or the club you are currently racing in.
   - If it reads **More than one club fits this stage**, press **Load my clubs** and pick your club.
   - If it reads **Waiting for a stage** while you are driving a Time Trial, check that **Time Trial tower** is switched on under the [More](Standalone-app-More) tab.
   - If you started WRC rival tower in the middle of a stage, the tower waits until the next stage before appearing. It never joins a stage whose clock is already running.

## Stream and browser source problems

### Status row says Another program is serving on port 8889

Something else is already listening on port `8889`. While this shows, the standalone app pauses serving the tower, locks **Sign in to RaceNet**, **Sign out** and most settings, and shows `Nothing showing` in the Dashboard picture so it does not display another program's page.

- If SimHub is running with an older version of the WRC rival tower plugin that does not stand down for the standalone app, update the SimHub plugin to `v1.3.0` or later, or disable it in SimHub. The standalone app starts automatically within a few seconds once the port frees.
- If another program uses `8889`, open the [More](Standalone-app-More) tab, change **Port** to another number between `1024` and `65535`, press Enter, and update the URL in your Streamlabs Desktop or OBS browser source.

### Browser source is empty in Streamlabs Desktop or OBS

The overlay page is transparent outside a stage. To test it:

1. Check that **Tower on** is switched on on the **Dashboard** tab.
2. Turn on **Show test tower** under the live picture on the **Dashboard** tab.
3. Verify that the browser source URL in Streamlabs Desktop or OBS matches **Browser source address** on the **Dashboard** tab.
4. If Streamlabs Desktop or OBS started before WRC rival tower, wait about 15 seconds for the page to reconnect by itself. If it still stays blank, open the browser source properties and click **Refresh cache of current page**.

### Wrong rivals in Time Trial

EA Sports WRC does not tell the app whether a Time Trial stage is dry or wet. Check **Dry** / **Wet** and **Friends** / **All players** on the **Dashboard** tab before starting the run. If you changed them partway through, restart the stage.

## Reporting a problem

Include the app's log and version line when opening an issue on [the Issues page](https://github.com/soend/wrc-rival-overlay/issues).

1. Open the **More** tab.
2. Copy the version line at the bottom of the **About** card, such as `Installed version v1.3.0, built from commit ...`.
3. Under **Advanced**, click **Open log folder**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-more-log-button.png" width="700" alt="The Advanced section on the More tab with the Open log folder button highlighted">

4. Attach today's `.log` file, named like `2026-12-10.log`. Log files never contain your RaceNet token or player name.

If the app crashed before it could open its logs folder, check for a `crash.txt` file inside `%LOCALAPPDATA%\WrcRivalOverlay` and attach that too.
