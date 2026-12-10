The **Appearance** tab holds every setting for what the tower shows on a stage, what happens after the finish, and how the tower looks. On the right side sits a live preview that updates as you move sliders or pick options without sending anything to your stream.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-appearance.png" width="700" alt="The Appearance tab with the Rivals and After the finish settings on the left and the actual-size local preview on the right">

## Local preview and step buttons

The checkerboard frame on the right draws a local-only test tower that never goes out to Streamlabs Desktop or OBS. It ignores **Tower on**, so you can style the tower while your live browser source stays hidden.

Unlike **Show test tower** on the Dashboard, this preview stays paused on one moment of a stage until you pick another with the buttons straight under the frame:

- **Start** shows the tower before the first split, when stage gaps show as dashes.
- **Split 1**, **Split 2** and **Split 3** show the stage after each split. The tab opens on **Split 2**, where every rival has a stage gap and stage order differs from rally order.
- **Finish** shows the finished stage result.
- **Rally standings** shows the between-stages standings board, even while **Rally standings** is switched off, so you can check how tall it gets before turning it on.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-appearance-standings.png" width="700" alt="The Appearance tab with Rally standings selected under the preview, showing the made-up rally standings board">

Changes show straight away on the active step. When a change would not be visible on the step currently showing, the preview switches automatically to one that shows it:

- Turning on **Rally standings** or changing **Standings rows** switches the preview to **Rally standings**.
- Turning off **Rally standings**, or changing **Rivals per side** or **Tower order** while viewing **Rally standings**, switches back to the stage step you had open before.
- Changing **Tower order** while on **Start** switches to **Split 2**, since both orders look identical before the first split.

Whenever the window is big enough, the preview draws the tower at actual stream size. One pixel here equals one pixel of a 1920 by 1080 stream, regardless of Windows display scaling, with the real distance from the edges kept intact. When the window is too small for the tower or for a tall standings board, the preview scales down so nothing is cut off. The line under the buttons tells you which scale is showing, either `Actual size. One pixel here is one pixel of a 1920 by 1080 stream.` or `Shown at <N>% of its size on stream. Make the window bigger to see it at actual size.`

Click **Reset appearance** at the right end of the step buttons to put **Place and size**, **Colours** and **Text sizes** back to their defaults. It does not change **Rivals** or **After the finish**.

## Rivals

These two settings control which rivals appear and how rows are sorted.

| Setting | Default | Range or choices | When it applies |
| --- | --- | --- | --- |
| **Rivals per side** | `2` | `1`, `2`, `3` | Next stage or run. Updates the preview at once. |
| **Tower order** | `Rally time` | `Rally time`, `Stage time` | At once |

**Rivals per side** sets how many drivers appear above you and how many below you.

**Tower order** sorts the rows by **Rally time** for the overall gap, or by **Stage time** for the current stage gap. In **Stage time** order, each driver keeps their overall rally position number and the bottom line still counts rally places. Time Trial runs and the first stage of a club rally look the same in either order.

## After the finish

These settings control what stays on screen after you cross the finish line and between club rally stages.

| Setting | Default | Range or choices | When it applies |
| --- | --- | --- | --- |
| **Result hold** | `15 s` | `0 s` to `120 s` | Next stage finish |
| **Always show** | Off | On or off | At once |
| **Rally standings** | Off | On or off | At once |
| **Standings rows** | `10` | `3` to `20` | At once |

**Result hold** sets how many seconds the finished stage tower stays visible after you finish.

**Always show** keeps the finished stage tower on screen until your next stage starts instead of hiding it when **Result hold** runs out. If **Rally standings** is also on, the standings board takes its place once **Result hold** finishes.

**Rally standings** fills the gap between club rally stages with the top of the overall standings, showing each driver's total time and gap to the leader, plus your own row at the bottom if you sit outside the top rows. The board updates once a minute while up, and also appears straight away if you retire from a stage. Before you have finished a stage in the rally, it shows the first stage's times. Because EA Sports WRC reports nothing until a stage loads, pin your club on the [Dashboard](Standalone-app-Dashboard) if you want the standings board visible before your first stage of the session.

**Standings rows** sets how many drivers from the top of the overall standings appear on the standings board, from `3` to `20`.

## Place and size

Scroll down the left column to adjust where the tower sits on the 1920 by 1080 browser source page and how big it is. Keep the browser source itself covering your whole stream scene so these settings line up cleanly with the screen edges.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/app-appearance-look.png" width="700" alt="The Appearance tab scrolled down to Place and size and Colours, with the colour boxes and swatches on the left">

| Setting | Default | Range or choices | When it applies |
| --- | --- | --- | --- |
| **Corner** | `Top right` | `Top right`, `Top left`, `Bottom right`, `Bottom left` | At once |
| **Distance from edges, px** | `40`, `40` | Side `0` to `1920`, top or bottom `0` to `1080` | At once |
| **Size** | `100%` | `50%` to `200%`, in 5% steps | At once |

In **Distance from edges, px**, the first box is the gap from the left or right edge and the second box is the gap from the top or bottom edge, measured in pixels on the 1920 by 1080 page. Each valid whole number applies as you type. Press Enter or click out of the box to finish.

## Colours

Every colour box accepts a 3-digit or 6-digit hex code such as `#3ddc84` and shows a colour swatch beside it. A valid hex code updates the preview as you type; if you leave an invalid value, it reverts when you press Enter or leave the box.

| Setting | Default | What it colours | When it applies |
| --- | --- | --- | --- |
| **Ahead colour** | `#3ddc84` | Gaps where you are faster, and places gained | At once |
| **Behind colour** | `#ff5a4d` | Gaps where you are slower, and places lost | At once |
| **Highlight colour** | `#f84800` | Your own row and the stage progress marks | At once |
| **Panel opacity** | `88%` | Solidity of the tower background, `0%` for text only to `100%` fully solid | At once |

## Text sizes

Each part of the tower has its own text size slider from `50%` to `200%` in 5% steps, all defaulting to `100%` and applying at once. Larger text expands the rows and the overall tower box to match, and **Size** under **Place and size** still scales the whole tower on top.

- **Title text** sizes the stage or rally name at the top.
- **Headings text** sizes the split progress or standings line and the column headings.
- **Names text** sizes driver names in the rows.
- **Positions text** sizes the place numbers inside the white boxes.
- **Times text** sizes times and gaps in the rows.
- **Bottom line text** sizes the status line under the rows and notices shown in the tower's place.
