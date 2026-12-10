Setup takes four steps in order: download and start the app, sign in to RaceNet, switch on telemetry in EA Sports WRC, and add the browser source to your streaming software.

## Requirements

- Windows 10 version 1903 or later, or Windows 11, 64-bit
- EA Sports WRC, started at least once so it creates its telemetry folder
- Streamlabs Desktop, OBS or another streaming app that supports a browser source
- A RaceNet account, using the same EA account you drive on
- Microsoft's WebView2 runtime, which the sign-in window and live tower pictures need. Windows 11 already includes it. On Windows 10, install it from [Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

You do not need SimHub, and you do not need to install .NET.

## 1. Download and start the app

The standalone app is a single file named `WrcRivalOverlay.exe`. Put it in any folder where you want to keep it, such as a `WrcRivalOverlay` folder in your Documents or Programs folder, rather than running it straight from Downloads.

1. Open the [latest release page](https://github.com/soend/wrc-rival-overlay/releases/latest).
2. Scroll to **Assets** at the bottom of the release.
3. Click `WrcRivalOverlay-Standalone-v<version>.zip`, for example `WrcRivalOverlay-Standalone-v1.3.0.zip`. Ignore `WrcRivalOverlay-Plugin-...`, which is for SimHub, and ignore the two "Source code" links.
4. Open the zip in File Explorer and extract `WrcRivalOverlay.exe` into the folder where you want to keep it.
5. Double-click `WrcRivalOverlay.exe` to start the app.
6. Because the app is not code-signed yet, Windows SmartScreen may show a "Windows protected your PC" warning the first time. Click **More info**, then **Run anyway**.

On its first start, the app unpacks its support files into `%LOCALAPPDATA%\WrcRivalOverlay\lib` automatically. It does not create Start menu entries or add itself to Windows startup. If you want a shortcut on your desktop or taskbar, create one for `WrcRivalOverlay.exe`.

## 2. Sign in to RaceNet

1. On the **Dashboard** tab, find the status row at the top reading **Not signed in** and click **Sign in to RaceNet**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard-first-start.png" width="700" alt="The Dashboard tab on first start with the Sign in to RaceNet button highlighted in the status row">

2. In the **Sign in to RaceNet** window that opens, sign in with your EA account. The top of the window shows the address of the page asking for your login. Your password stays inside that window and the app never sees it.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-signin-window.png" width="460" alt="The Sign in to RaceNet window showing the EA account sign-in page">

3. Once RaceNet loads signed in, the window closes by itself.
4. Under the ready check on the **Dashboard** tab, the **RaceNet** line now shows a green tick with **Signed in as** and your account name in bold, plus a **Sign out** link on the right.

The app keeps the RaceNet token on your PC and renews it while it runs. If neither the app nor the SimHub plugin runs for more than a day, the token runs out. On the next start, the app tries to renew it quietly using the saved browser session. If that fails too, the status row changes to **Sign in again** with a **Sign in to RaceNet** button, and Windows shows a notification if the app is minimised in the tray. Nothing about your sign-in ever appears on stream.

Clicking **Sign out** deletes the RaceNet token and clears the saved browser session on your PC. If you also have the SimHub plugin installed, signing out signs out both.

## 3. Switch on game telemetry

Without SimHub, the app receives stage progress and split times straight from EA Sports WRC over UDP. EA Sports WRC sends no telemetry until its config file tells it where to send packets. The app can add its own entries for you with one click.

1. If you have never launched EA Sports WRC on this PC, start the game once and quit it so it creates `My Games\WRC\telemetry` inside your Documents folder. If the folder is missing, the status row reads **Start the game once** and waits for you to do this.
2. On the **Dashboard** tab, find the status row reading **Telemetry is not switched on** and click **Switch telemetry on**.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-telemetry-switch-on.png" width="700" alt="The Dashboard tab with the Switch telemetry on button highlighted in the status row">

3. If EA Sports WRC is already running, restart the game. The status row reads **Restart the game to switch telemetry on** until the game starts fresh and reads its config. If the game is closed, the change takes effect the next time you start it.

Check the **Game telemetry** line in the ready check on the **Dashboard** tab. It should show a green tick and **Switched on, port 20888** or another port number if 20888 was already taken.

### What this changes in the game

The app never edits the game's files until you click **Switch telemetry on** or **Move to a free port**.

- Before its first edit, the app saves a copy of your original `config.json` as `config.rivaltower-backup.json` in `Documents\My Games\WRC\telemetry`. It never overwrites that backup.
- It writes its packet definition file to `udp\rivaltower.json` and adds two entries for `rivaltower` to `config.json`, sending only to `127.0.0.1` on a free UDP port starting from `20888`.
- Every other tool's entries in `config.json`, such as SimHub, a motion rig or a wheel tool, stay untouched.
- If your Documents folder lives in OneDrive, the app finds it through Windows' Documents location automatically.

Closing the app leaves these entries in place so you do not have to click the button again next time. If you ever want to take them back out, click **Remove from the game's config** on the **Game telemetry** line of the **Dashboard** tab. If a game update or another tool removes the app's entries later, the **Switch telemetry on** button comes back.

## 4. Add the tower to your stream

Follow [Add the tower to your stream](Add-the-tower-to-your-stream) for the Streamlabs Desktop and OBS browser source steps. Three small details differ for the standalone app:

1. Find **Browser source address** near the bottom of the left column on the **Dashboard** tab, `http://127.0.0.1:8889/` by default, and click **Copy**.
2. To test that the browser source works in Streamlabs Desktop or OBS, turn on **Show test tower** under the live picture on the right side of the **Dashboard** tab. The test tower plays both in the app's right-hand frame and on your stream preview.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard-address.png" width="700" alt="The Dashboard tab with the Copy button next to Browser source address and the Show test tower switch highlighted">

3. To adjust the tower's corner, size, colours or text sizes without putting a test tower on stream, open the [Appearance](Standalone-app-Appearance) tab. Its preview is local to the app window and never appears on the browser source.

Once the test tower shows in Streamlabs Desktop or OBS, turn off **Show test tower**. Even if you forget, it turns itself off as soon as a real stage starts.

## Next steps

- Learn every card and status line on the [Dashboard](Standalone-app-Dashboard) tab, including pinning a club and setting dry or wet Time Trial runs.
- Customise the look, rival count and rally standings on the [Appearance](Standalone-app-Appearance) tab.
- See what the tower displays while you drive in [What the tower shows](What-the-tower-shows).
