Open **WRC rival tower** in SimHub's left menu to reach every setting. Changes save by themselves, and the standalone app uses the same settings. Hover over the `?` icon next to any setting to read its short help text.

Most settings apply right away. **Rivals per side**, **Time Trial tower**, and the two Time Trial choices at the top take effect from the next stage or run. For text boxes such as distances, colours, and port, press Enter or click outside the box to apply your edit. If the value is not valid, the box resets to the current setting.

## Top banners

Two blue banners can appear above **STATUS**.

When a newer release is on GitHub, the first one reads `Version v<tag> is out. Download it from GitHub, then close SimHub and copy the new files over the old ones, the same way you installed it. Your settings and RaceNet sign-in are kept.`

When the standalone WRC rival tower app is running on the same PC, the second one reads `The WRC rival tower app is running and serves the tower. Change settings and sign in there. Close the app to hand the tower back to SimHub.` While it shows, every setting below **STATUS** is greyed out until you close the standalone app.

## STATUS

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-status.png" width="700" alt="The STATUS section at the top of the plugin's screen, showing the status banner, browser source address, and Copy button">

The status banner reports what the tower is doing right now. Its colour reflects its state: green when the tower or test tower is live on stream, amber when something needs your attention, and grey while idle or switched off. See [[SimHub plugin Troubleshooting]] for every status message.

**Browser source address** shows the local URL to paste into Streamlabs Desktop or OBS, `http://127.0.0.1:8889/` by default. Press **Copy** to put it on your clipboard. See [[Add the tower to your stream]] for browser source setup.

## Club rally and Time Trial cards

Directly under **STATUS**, two side-by-side cards hold the settings that EA Sports WRC does not send in telemetry.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-choice-cards.png" width="700" alt="The two choice cards under STATUS: Driving a club rally? Pick your club. on the left and Driving a Time Trial? Pick the surface and the rivals. on the right">

### Driving a club rally? Pick your club.

Leave this list on **Any of my clubs** most of the time. When a club stage starts, the plugin checks your active RaceNet clubs and picks the open rally that matches the stage and car class.

You only need to pin a club if two or more of your clubs run an open rally on the same stage and car class at the same time, or if you want **Rally standings** shown before you drive your first stage of the session.

When the plugin cannot tell which club you are in, the status banner reads `More than one open club rally fits this stage. Pin a club to choose.` and the stream shows this notice until you pin a club or finish the stage:

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-notice.png" width="440" alt="Stream notice reading More than one club fits this stage. Pin your club in WRC rival tower.">

Before showing that notice, the plugin rules out any club rally where you have not driven the previous stage yet. After you finish a stage where the notice appeared, the plugin checks which club received your time and remembers that rally for the rest of the club rally, even across SimHub restarts. Usually only the first stage of a rally can be ambiguous.

If the status banner names the wrong club, or asks you to pin one:

1. Press **Load my clubs** in the **Driving a club rally? Pick your club.** card. Until you press it, the list only contains **Any of my clubs**. Clubs with no active club rally appear with `, no championship running` after their name.
2. Open the dropdown and select the club you are driving in, such as `Example Rally Club`.

   <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-pinned-club.png" width="700" alt="The Driving a club rally? Pick your club. card with Example Rally Club selected and Load my clubs beside it">

You can pin a club mid-stage. The plugin searches again immediately and catches up with every split you already crossed.

While a club is pinned, the plugin searches only that club. Switch it back to **Any of my clubs** when you move to another club. Restarting SimHub also resets the list back to **Any of my clubs** automatically.

### Driving a Time Trial? Pick the surface and the rivals.

This card appears only while **Time Trial tower** is ticked under **TOWER**. When **Time Trial tower** is off, this card hides and the club card spans the full width.

- **Dry** or **Wet** chooses which Time Trial surface board to compare against. Default is **Dry**. EA Sports WRC does not tell SimHub whether a stage is dry or wet, so press **Wet** before starting a wet stage and **Dry** again for dry stages.
- **Friends** or **All players** chooses whether your rivals come from your RaceNet friends board or from the board of everyone. Default is **Friends**.

The plugin reads both choices when a Time Trial run starts. If you switch surface or rivals partway through a run, restart the stage. The status banner shows the surface in use, for example `Time Trial, Bergsøytjønn, wet`.

## RACENET

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-racenet-signed-in.png" width="700" alt="The RACENET section while signed in as Driver, showing the green banner and the Sign out button">

This section manages your RaceNet sign-in:

- While signed out, the banner reads `Not signed in. Use Sign in to RaceNet.` and shows **Sign in to RaceNet**.
- While signed in, the banner turns green with a checkmark and reads `Signed in as <your account name>.`, and **Sign out** replaces **Sign in to RaceNet**.
- If RaceNet rejects the saved RaceNet token, the plugin tries a silent renewal first. If that fails, the banner turns amber and starts with `Sign in again:`. Press **Sign in to RaceNet** to sign in again.

Pressing **Sign out** deletes the saved RaceNet token and clears the sign-in window's saved cookies from your PC.

## TOWER

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-tower.png" width="700" alt="The TOWER section showing all controls from Tower on down to Show test tower">

| Setting | Default | What it does |
| --- | --- | --- |
| **Tower on** | On | Turns the rival tower on or off on the browser source without touching Streamlabs Desktop or OBS. Turning it off hides the test tower too. |
| **Button to show or hide the tower** | Unbound | Press **Click to configure**, then press a wheel or keyboard button to toggle **Tower on** while driving. |
| **Rivals per side** | `2` | Number of rivals shown above and below you, from `1` to `3`. Takes effect from the next stage or run. |
| **Tower order** | `Rally time` | Choose `Rally time` to sort rows by overall gap, or `Stage time` to sort by stage gap while keeping each driver's rally place. Time Trial and a rally's first stage look the same either way. |
| **Time Trial tower** | On | Shows the tower during Time Trial runs too. Unticking it hides the Time Trial card at the top of the screen. Takes effect from the next run. |
| **Result hold** | `15 s` | How many seconds the finished tower stays on screen after you cross the finish line, from `0 s` to `120 s`. |
| **Always show** | Off | Keeps the finished tower on screen until your next stage instead of hiding after **Result hold**. If **Rally standings** is also ticked, the standings board takes its place after **Result hold**. |
| **Rally standings** | Off | Shows the top of the overall standings between club rally stages after **Result hold**, and straight away after a retirement. Updates every 60 seconds while up. |
| **Standings rows** | `10` | How many drivers from the top appear on the rally standings board, from `3` to `20`. Your own row appears separated below them if you are lower down. |
| **Show test tower** | Off | Plays a made-up four-split stage on the browser source so you can check placement and style. Never saved as on, and switches itself off when a real stage starts. |

### More about Rally standings

Before you finish any stage in a rally, the standings board shows the first stage's times instead of rally totals. Because EA Sports WRC sends no telemetry until a stage loads, the plugin cannot know which rally you plan to drive at startup. If you want the standings board visible before your first stage of the session, pin your club in the **Driving a club rally? Pick your club.** card. Without a pinned club, the board first appears after you finish or retire from a stage.

While **Show test tower** is ticked and **Rally standings** is on, each test pass ends with a made-up standings board listing **Standings rows** drivers plus your own row below them. That is the tallest the board can get, so you can check how it fits on your stream.

## APPEARANCE

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-appearance.png" width="700" alt="The APPEARANCE section showing Corner, Distance from edges, Size, colours, opacity, six text size sliders, Preview, and Reset appearance">

| Setting | Default | What it does |
| --- | --- | --- |
| **Corner** | `Top right` | Corner of the 1920 by 1080 browser source where the tower sits: `Top right`, `Top left`, `Bottom right`, or `Bottom left`. |
| **Distance from edges, px** | `40`, `40` | Pixels from the corner on the 1920 by 1080 page. First box is distance from the side edge, `0` to `1920`. Second box is distance from the top or bottom edge, `0` to `1080`. |
| **Size** | `100%` | Scales the entire tower from `50%` to `200%` in 5% steps. |
| **Ahead colour** | `#3ddc84` | Hex colour, `#rgb` or `#rrggbb`, for gaps where you are faster and places gained. Green by default. |
| **Behind colour** | `#ff5a4d` | Hex colour for gaps where you are slower and places lost. Red by default. |
| **Highlight colour** | `#f84800` | Hex colour for your own row, the stage title bar, split progress segments, and the sort arrow. Orange by default. Text on your row switches to dark navy if you pick a pale colour. |
| **Panel opacity** | `88%` | Background solidity from `0%` to `100%`. `100%` is solid navy. `0%` shows only the text and chips. |
| **Title text** | `100%` | Text size for the stage or rally name at the top, `50%` to `200%`. |
| **Headings text** | `100%` | Text size for the split progress or standings line and column headings, `50%` to `200%`. |
| **Names text** | `100%` | Text size for driver names in the rows, `50%` to `200%`. |
| **Positions text** | `100%` | Text size for the place numbers in the white boxes, `50%` to `200%`. |
| **Times text** | `100%` | Text size for stage times and gaps, `50%` to `200%`. |
| **Bottom line text** | `100%` | Text size for the bottom position line and stream notices, `50%` to `200%`. |

Bigger text makes the rows and the panel widen or grow to fit, and **Size** scales the whole tower on top of those text sizes.

Two buttons sit at the bottom of **APPEARANCE**:

- **Preview** opens a separate **Rival tower preview** window showing the browser source page at half size, 960 by 540, on a dark background. It switches **Show test tower** on while open and switches it off again when you close the window, unless you already had **Show test tower** ticked. While the preview window is open, the test tower also shows on your Streamlabs Desktop or OBS browser source. Changes appear on the next split or pass.
- **Reset appearance** restores **Corner**, **Distance from edges, px**, **Size**, the three colours, **Panel opacity**, and all six text size sliders to their defaults.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-preview-window.png" width="650" alt="The Rival tower preview window showing the test tower at half size on a dark background">

## ADVANCED

Both groups under **ADVANCED** start collapsed every time you open the screen. Most drivers never need them.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-advanced.png" width="700" alt="The ADVANCED section with both Web server and Save RaceNet data expanded">

### Web server

**Port** sets the local port in the browser source address, `8889` by default, from `1024` to `65535`. Change it only if another program on your PC already uses `8889`. After changing it, copy the new **Browser source address** from **STATUS** into Streamlabs Desktop or OBS.

### Save RaceNet data

**Save RaceNet data** is Off by default. Tick it only when asked to for a bug report. While ticked, the plugin saves every RaceNet response to `%LOCALAPPDATA%\WrcRivalOverlay\racenet-saves` and checks your own split times from RaceNet after each club stage. Press **Open folder** to open that folder in File Explorer. Saved files contain real RaceNet driver names and club names, so do not post them publicly.

## ABOUT

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/plugin-about.png" width="700" alt="The ABOUT section with GitHub links, unofficial fan project notice, license links, and version number">

The **ABOUT** section has links to **the project's GitHub page**, **the Issues page**, the **MIT License**, and the **SIL Open Font License** for Titillium Web, along with the unofficial fan project notice and the installed version with its build commit.
