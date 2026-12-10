## SimHub does not list the plugin

Windows often blocks DLL files downloaded from the internet.

1. Close SimHub completely, including the tray icon next to the clock.
2. Right-click the downloaded `WrcRivalOverlay-Plugin-v<version>.zip` file and choose **Properties**.
3. At the bottom of the **General** tab, tick **Unblock** and press **OK**.
4. Extract or open the zip again and copy all eight `WrcRivalOverlay.*` files into your SimHub folder next to `SimHubWPF.exe`, replacing the old copies.
5. Start SimHub and check **Settings**, then **Plugins** for **WRC rival tower**.

Also double-check that you copied all eight files directly into the SimHub folder next to `SimHubWPF.exe`, not into a `Plugins` subfolder.

## The sign-in window does not open

On Windows 10, install Microsoft WebView2 from [Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703), restart SimHub, and try **Sign in to RaceNet** again.

If it still fails, or you are on Windows 11, your SimHub version may ship a different WebView2 version than the plugin was built against. Report your SimHub version on the [Issues page](https://github.com/soend/wrc-rival-overlay/issues).

## Sign-in is stuck or keeps failing

1. Close SimHub completely, including the tray icon next to the clock.
2. Open File Explorer, paste `%LOCALAPPDATA%` into the address bar, and press Enter.
3. Open the `WrcRivalOverlay` folder.
4. Delete `signin.dat` and the `browser` folder. Leave `settings.json` and the other files alone so you keep your settings.
5. Start SimHub and press **Sign in to RaceNet** again.

## Browser source stays blank

1. Tick **Show test tower** at the bottom of the **TOWER** section first. Outside a live stage, the browser source is completely transparent on purpose.
2. If the test tower still does not appear, check that **Tower on** is ticked under **TOWER**.
3. Check that the browser source **URL** in Streamlabs Desktop or OBS matches **Browser source address** under **STATUS**.
4. If Streamlabs Desktop or OBS opened before SimHub, wait about 15 seconds for the source to reconnect. If it stays on an error page, open the browser source's settings and press **Refresh cache of current page**.

## Tower stays hidden during a live stage

1. Check SimHub's **Home** screen while driving. If it still reads "Waiting for data" under **Game config.**, SimHub is not receiving telemetry from EA Sports WRC. Repeat step 6 in [[SimHub plugin Install]].
2. If SimHub started or connected after the stage clock was already running, the tower stays hidden until your next run. Restart the stage or wait for the next one.
3. Check the status banner under **STATUS** on the plugin's screen. It explains why the tower is hidden.

## What the status banner means

| Status message | What it means and what to do |
| --- | --- |
| `The game is not in a club rally stage or a Time Trial.` | Normal in menus, shakedowns, or other game modes. |
| `Showing the test tower.` | **Show test tower** or **Preview** is active. Untick it or close the preview window when done. |
| `The tower is switched off.` | **Tower on** is unticked, or was toggled off with your bound wheel or keyboard button. Tick **Tower on** again. |
| `Sign-in needed. Use Sign in to RaceNet.` | Scroll to **RACENET** and press **Sign in to RaceNet**. |
| `No open club rally has a stage you have not driven on this route with this car class.` | Either you already finished this stage in your open clubs, or a club you pinned earlier is still selected. Check **Driving a club rally? Pick your club.** and set it back to **Any of my clubs** if needed. |
| `More than one open club rally fits this stage. Pin a club to choose.` | Two or more of your clubs are running an open rally on this stage and car class. Pick your club in **Driving a club rally? Pick your club.** See [[SimHub plugin Settings]]. |
| `No driver has finished this stage yet, so there are no rivals.` | You are the first person in the rally to drive this stage, so RaceNet has no split times to compare against yet. |
| `No friend has a time on this stage with this car class and surface, so there are no rivals.` | None of your RaceNet friends have a Time Trial time on that route, car class, and surface. Check **Dry** vs **Wet**, or switch to **All players**. |
| `Nobody has a time on this stage with this car class and surface, so there are no rivals.` | The board of everyone has no times for that route, car class, and surface. Check **Dry** vs **Wet**. |
| `The run ended early, so the tower is hidden until the next stage.` | You retired, took terminal damage, or restarted from the pause menu. The tower returns on the next run. |
| `RaceNet error: ...` | RaceNet could not be reached or returned an error. The plugin retries automatically during a stage. |
| `The WRC rival tower app serves the tower.` | The standalone WRC rival tower app is running on this PC and owns the tower. See the next section. |

## Running alongside the standalone app

You can have both the SimHub plugin and the standalone WRC rival tower app on the same PC. Only one serves the tower at a time, and the standalone app takes priority.

While the standalone app is open, the plugin stands down automatically. It stops serving the web page, stops polling RaceNet, closes any open **Preview** or sign-in window, greys out its settings, and shows this blue banner at the top of the screen:

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-stand-down.png" width="700" alt="The plugin's screen while standing down, showing the blue banner saying The WRC rival tower app is running and serves the tower and greyed-out settings below">

When you close the standalone app, the plugin takes the tower back within a few seconds and reloads your shared settings and RaceNet sign-in from `%LOCALAPPDATA%\WrcRivalOverlay`. Your Streamlabs Desktop or OBS browser source reconnects by itself because both hosts use the same address.

## Reporting a problem

Open a report on the [Issues page](https://github.com/soend/wrc-rival-overlay/issues) and include:

- The plugin version shown at the bottom of **ABOUT**
- Your SimHub version
- What the status banner under **STATUS** said
- The plugin's lines from `SimHub.txt` in the `Logs` folder inside your SimHub folder. Copy the lines starting with `WRC rival tower:`. Those lines never contain your RaceNet token.
