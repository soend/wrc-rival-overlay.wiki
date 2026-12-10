This page takes you from a fresh download to a SimHub plugin that is signed in to RaceNet and reading EA Sports WRC telemetry. After step 6, continue to [[Add the tower to your stream]].

SimHub needs to be installed and opened at least once before you start.

## 1. Download the plugin

1. Open the [Releases page](https://github.com/soend/wrc-rival-overlay/releases/latest). It opens on the newest version.
2. Scroll down to **Assets** at the bottom of the release.
3. Click `WrcRivalOverlay-Plugin-v<version>.zip`, for example `WrcRivalOverlay-Plugin-v1.3.0.zip`. Ignore `WrcRivalOverlay-Standalone-...` and the two Source code links.

The zip lands in your Downloads folder.

## 2. Find your SimHub folder

Find the folder that holds `SimHubWPF.exe`. On most PCs that is:

```
C:\Program Files (x86)\SimHub
```

If it is not there, right-click the SimHub shortcut on your desktop or Start menu and choose **Open file location**. If that opens a folder of shortcuts, right-click the SimHub shortcut there and choose **Open file location** again.

## 3. Copy the files into SimHub

1. Close SimHub completely. It keeps running as an icon next to the clock, so close it from the tray too.
2. Open the downloaded zip by double-clicking it, or right-click it and choose **Extract All**.
3. Select all eight files inside:

   ```
   WrcRivalOverlay.Core.dll
   WrcRivalOverlay.Core.pdb
   WrcRivalOverlay.Host.dll
   WrcRivalOverlay.Host.pdb
   WrcRivalOverlay.Plugin.dll
   WrcRivalOverlay.Plugin.pdb
   WrcRivalOverlay.Web.dll
   WrcRivalOverlay.Web.pdb
   ```

4. Copy those eight files straight into your SimHub folder next to `SimHubWPF.exe`. Do not put them in a subfolder such as `Plugins`.
5. If Windows asks for administrator permission, press **Continue**.

## 4. Turn the plugin on in SimHub

1. Start SimHub.
2. SimHub asks whether to enable the new plugin **WRC rival tower**. Press **Yes**. If it does not ask, open **Settings**, then **Plugins**, find **WRC rival tower** in the list and tick it.
3. Click **WRC rival tower** in SimHub's left menu to open the plugin's screen.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-simhub-menu.png" width="700" alt="WRC rival tower in SimHub's left menu">

If SimHub does not list the plugin at all, Windows may be blocking the downloaded files. See [[SimHub plugin Troubleshooting]] for how to unblock the zip.

## 5. Sign in to RaceNet

1. On the plugin's screen, scroll to the **RACENET** section and press **Sign in to RaceNet**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-racenet-sign-in.png" width="700" alt="The RACENET section of the plugin's screen while signed out, with the Sign in to RaceNet button highlighted">

2. Sign in with your EA account in the window that opens. Your password stays inside that window and never passes through the plugin.
3. Wait for the window to close by itself. The banner turns green and reads "Signed in as" with your account name, and **Sign out** replaces **Sign in to RaceNet**.

The plugin keeps the RaceNet token on your PC and renews it while SimHub runs. If SimHub stays closed for more than a day, the RaceNet token runs out. The next time SimHub starts, the plugin tries to sign in again out of sight. If that fails, Windows shows a notification and the screen reads "Sign in again". Nothing about sign-in ever appears on your stream.

## 6. Set up EA Sports WRC in SimHub

The plugin learns where you are on a stage from the game's telemetry through SimHub. EA Sports WRC sends no telemetry until it is configured, so SimHub has to switch it on once. Without this step the tower stays hidden during every stage.

1. Start EA Sports WRC once and quit it so the game creates its settings folder.
2. Open SimHub's Home screen and check that **EA WRC** is the active game. If another game is active, press **Change active game** and pick **EA WRC**.
3. Press **Game config.**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-simhub-game-config-button.png" width="700" alt="EA WRC as the active game on SimHub's Home screen, with the Game config. button highlighted">

4. On the **Telemetry** tab, check **Automatic Game configuration**. It should read "Game is properly configured". If it shows a problem, use the fix SimHub offers there. Leave the UDP port as it is.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-simhub-game-config.png" width="700" alt="SimHub's Game Configuration window for EA WRC on the Telemetry tab, reading Game is properly configured">

5. If EA Sports WRC was running, restart the game.

To check that telemetry reaches SimHub, start driving a stage. On SimHub's Home screen, the line under **Game config.** reads "Waiting for data" until the game sends telemetry. If it still says "Waiting for data" while you are driving, run through the steps above again.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-simhub-waiting-for-data.png" width="700" alt="Waiting for data under Game config. on SimHub's Home screen">

Other telemetry tools, such as motion rig or wheel software, can overwrite the game's telemetry config. Run SimHub's fix again after setting those up.

Now move on to [[Add the tower to your stream]].

## Updating

When a new version comes out, the plugin shows a Windows notification and a blue banner at the top of its screen in SimHub. Click either one to open the release page on GitHub. The plugin checks when SimHub starts and every 12 hours after that, and notifies you once per version.

1. Download the new `WrcRivalOverlay-Plugin-v<version>.zip` from GitHub.
2. Close SimHub completely, including the icon next to the clock.
3. Extract and copy all eight files into your SimHub folder, next to `SimHubWPF.exe`.
4. When Windows asks, choose **Replace the files in the destination**.
5. Start SimHub. Your settings and RaceNet sign-in are kept.

## Uninstalling

1. Open the plugin's screen in SimHub and press **Sign out** under **RACENET** if you want the RaceNet token removed too.
2. Close SimHub completely, including the tray icon next to the clock.
3. Open your SimHub folder and delete the eight `WrcRivalOverlay.*` files.
