The **Dashboard** tab is the main screen you glance at before and during a session. It tells you whether everything is ready, holds the club and Time Trial choices the game cannot report, and shows a live close-up of whatever the browser source is drawing.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard.png" width="700" alt="The Dashboard tab showing the status row, club and Time Trial cards, Tower on switch, ready check, browser source address and live picture">

## Status row

The coloured bar across the top shows the most important thing happening right now, with a one-click fix button whenever an action is needed. It shows only on the **Dashboard** tab.

- Green with a tick means the tower or test tower is live on stream.
- Blue or neutral with an `i` means the app is idle, waiting for the game or a stage, checking your sign-in, or switched off.
- Yellow or amber with an `!` means something needs your attention, such as signing in, switching telemetry on, or pinning a club.

When more than one condition applies, the row shows the most urgent one first: web port conflict, sign-in, telemetry, tower switched off, test tower, game not running, then the active stage. The ready check below always shows all four lines regardless of what the top row says.

| Headline | What it means | Button |
| --- | --- | --- |
| **Another program is serving on port 8889** | Another program or an older SimHub plugin is holding the browser source port. Wait for it to free, update or disable the old plugin, or change **Port** on the [More](Standalone-app-More) tab. | |
| **Not signed in** | You have not signed in to RaceNet yet. | **Sign in to RaceNet** |
| **Sign in again** | Your RaceNet token ran out and silent renewal failed. The second line gives the reason. | **Sign in to RaceNet** |
| **Checking RaceNet sign-in** | The app is verifying your stored sign-in on startup. | |
| **Renewing RaceNet sign-in** | Your token ran out and the app is renewing it quietly in the background. | |
| **Signing in to RaceNet** | The sign-in window is open and waiting for your EA login. | |
| **Start the game once** | `My Games\WRC\telemetry` or its `config.json` does not exist yet. Launch EA Sports WRC once, then return here. | |
| **The game's telemetry config is damaged** | `config.json` could not be read as valid JSON. The app changed nothing. | |
| **Telemetry is not switched on** | The app's entries are missing, disabled or outdated in the game's config. | **Switch telemetry on** |
| **Another program uses port 20888** | Another program or enabled telemetry entry uses the app's UDP port. | **Move to a free port** |
| **Restart the game to switch telemetry on** | You changed telemetry while EA Sports WRC was open. Restart the game so it reads the new config. | |
| **The tower is switched off** | **Tower on** is off. The second line reads "Tick Tower on to show it again." | |
| **Showing the test tower** | **Show test tower** is on and playing a made-up stage on the browser source. | |
| **Waiting for the game** | EA Sports WRC is not running. | |
| **Waiting for a stage** | EA Sports WRC is running, and you are not driving a club rally stage or Time Trial right now. Pausing for more than three seconds also shows this line without changing the tower on stream. | |
| **Picking rivals** | You started a stage and the app is fetching rivals from RaceNet. | |
| **Showing the tower** | Live on a stage. The second line names the club, rally, stage and rivals, or the Time Trial route and surface. | |
| **More than one club fits this stage** | Two or more of your clubs have an open rally on this stage and car class. Pin your club below. | |
| **No matching club rally** | None of your open clubs has an undriven stage on this route and car class. Check whether an earlier club is still pinned. | |
| **No rivals on this stage** | Nobody else has finished this stage yet, or no friend has a time on this Time Trial board. | |
| **Run ended early** | You retired from the stage. The tower stays hidden until the next stage, or shows rally standings if **Rally standings** is on. | |
| **RaceNet error** | RaceNet returned an error. The second line includes the details. | |

If a newer version of WRC rival tower is out, a banner appears right under the status row reading `WRC rival tower v<version> is out.` with an **Open the download page** link.

## Driving a club rally? Pick your club.

EA Sports WRC tells the app which route and car class you are driving, not which RaceNet club you entered. Normally the app searches all of your active clubs on RaceNet and picks the one with an open rally on that stage.

If two or more of your clubs run a rally on the same stage and car class at the same time, the app first tries to rule out clubs where you have not driven the earlier stages. If more than one still fits, the stream shows a notice in the tower's corner reading "More than one club fits this stage. Pin your club in WRC rival tower." Once you finish a stage, the app checks which club received your time and remembers that rally for later stages, so usually only the first stage hits a tie.

You can also pin a club if the app picked the wrong one, or if you want [Rally standings](Standalone-app-Appearance#after-the-finish) to appear on stream before you drive your first stage of the session.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard-club-card.png" width="700" alt="The Driving a club rally card with the club list and the Load my clubs button highlighted">

To pin a club:

1. Click **Load my clubs**. The list shows only **Any of my clubs** until you load your clubs from RaceNet. Clubs with no active championship show `, no championship running` after their name.
2. Open the dropdown list and pick the club you are racing in, such as `Example Rally Club`.

You can pin a club mid-stage. The app searches that club straight away and fills in the tower for the splits you have already passed.

While a club is pinned, the app searches only that club. Switch it back to **Any of my clubs** when you move to another club. Restarting the app also resets the list back to **Any of my clubs** automatically.

## Driving a Time Trial? Pick the surface and the rivals.

Time Trial keeps separate boards for dry and wet runs. EA Sports WRC does not tell the app whether the stage is dry or wet, so pick the board here before starting a run.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-dashboard-timetrial-card.png" width="700" alt="The Driving a Time Trial card with Dry, Wet, Friends and All players buttons">

- **Dry** or **Wet** chooses which Time Trial surface board to compare against. Default is **Dry**.
- **Friends** or **All players** chooses whether to compare against your friends board or the board of everyone. Default is **Friends**.

The active choice in each pair shows in the accent colour. Hover over either pair to see its help text.

The app reads these two choices when a run starts. If you switch **Dry** to **Wet** or change **Friends** to **All players** mid-run, restart the stage for it to take effect. The **Stage** line in the ready check and the status row show which board is in use, for example `Time Trial, Bergsøytjønn, wet` or `Time Trial, Bergsøytjønn, dry, all players`.

If you turn off **Time Trial tower** on the [More](Standalone-app-More) tab, this card hides and the club card stretches across the full width.

## Tower on

**Tower on** switches the tower on or off on your stream without touching Streamlabs Desktop or OBS. It defaults to on. While it is off, the test tower stays hidden on the browser source too. You can also toggle **Tower on** from the tray icon's right-click menu.

## Ready check

The four-row card under **Tower on** shows the state of every piece the tower depends on. A green tick means ready, grey dots mean waiting, and a yellow `!` means action needed.

- **RaceNet** shows your sign-in state and displays your RaceNet account name larger and bolder when signed in, so you can check at a glance that the right account is active. Click **Sign out** on the right to remove your token and sign out.
- **Game telemetry** shows whether telemetry is switched on and which UDP port the app listens on, such as `Switched on, port 20888`. While telemetry entries are in the game's config, **Remove from the game's config** appears on the right so you can delete them and the structure file cleanly.
- **Game** shows `EA Sports WRC is running` or `Not running`. The app checks every few seconds whether `WRC.exe` is running.
- **Stage** shows the active club, rally and stage, or the Time Trial route, surface and board. Outside a stage it reads `No stage yet`.

## Browser source address

This card shows the local web address for Streamlabs Desktop or OBS, `http://127.0.0.1:8889/` by default, with a **Copy** button. If you change **Port** on the [More](Standalone-app-More) tab, the address here updates to match.

A short setup reminder runs across the bottom of the **Dashboard** tab. For full Streamlabs Desktop and OBS instructions, see [Add the tower to your stream](Add-the-tower-to-your-stream).

## Live tower picture and Show test tower

The checkerboard frame on the right displays a live close-up of the exact browser source page sent to your stream. While nothing is on stream, it reads `Nothing showing`. The close-up zooms in on whichever corner the tower sits in so you can read the names and gaps inside the smaller box.

Under the frame is the **Show test tower** switch. Turn it on to play a made-up stage on your stream's browser source so you can check your Streamlabs Desktop or OBS setup before a rally. Turn it off when you finish, or start a real stage and it will turn itself off.

To tweak layout, colours or text sizes without sending a test tower to stream, use the [Appearance](Standalone-app-Appearance) tab instead.
