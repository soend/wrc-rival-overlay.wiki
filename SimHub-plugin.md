> [!WARNING]
> **Use it at your own risk.** This is an unofficial fan project. EA, Codemasters, the WRC and SimHub did not make it and do not endorse it.
>
> The plugin reads RaceNet with your own EA sign-in, the same way the racenet.com site does. EA's terms don't cover tools like this, so any trouble with your EA account is yours to deal with. EA can also change RaceNet at any time, and the plugin can stop working without warning.

WRC rival tower is a timing tower for streaming EA Sports WRC. While you drive a club rally stage, it compares you split by split against the drivers near you in the overall standings who have already finished that stage on RaceNet. In Time Trial, it compares you with the best times on that route, from your RaceNet friends or from every driver.

The SimHub plugin runs inside SimHub and serves the tower as a local web page. Streamlabs Desktop or OBS shows that page as a browser source on your stream. Nothing appears on your own game screen.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-in-game.jpg" width="700" alt="The rival tower over EA Sports WRC gameplay after the third of four splits">

## What you need

- Windows 10 or 11
- [SimHub](https://www.simhubdash.com/) 9.13 or later, installed and run at least once
- EA Sports WRC
- Streamlabs Desktop, OBS, or another streaming app with a browser source
- A RaceNet account, the same EA account you play on
- Microsoft WebView2, which the sign-in window needs. Windows 11 includes it. On Windows 10, install it from [Microsoft](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

## Set it up in order

1. [[SimHub plugin Install]] walks through downloading the zip, copying the files into SimHub, turning the plugin on, signing in to RaceNet, and switching on EA Sports WRC telemetry in SimHub.
2. [[Add the tower to your stream]] walks through adding the browser source in Streamlabs Desktop or OBS and checking it with the test tower.

## Next

- [[What the tower shows]] explains the columns, colours, split flashes, Time Trial mode, and rally standings between stages.
- [[SimHub plugin Settings]] explains every card, toggle, slider, and button on the plugin's screen in SimHub, including pinning a club and setting the Time Trial surface.
- [[SimHub plugin Troubleshooting]] covers common problems, what the status line says, updating, uninstalling, and running alongside the standalone app.
