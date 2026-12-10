WRC rival tower compares your live EA Sports WRC stage or Time Trial run against rivals who already have a finished time on RaceNet. It appears on your stream through a browser source and never draws on your own game screen.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-in-game.jpg" width="700" alt="The rival tower in the top right over EA Sports WRC gameplay after the third of four splits">

## Club rally stages

At the top of the tower, an orange bar shows the stage name. The segmented bar right beneath it marks each split, filling in as you cross them. The line under those segments reads `Split 1 not reached`, `Split 3 of 8`, or `Finish`.

Each rival row shows their place in the white box, their name, and two gap columns:

- **Stage** is your stage gap, meaning your cumulative time minus the rival's time at the last split you crossed. A minus gap in green means you are ahead on this stage. A plus gap in red means you are behind. A dash appears before the first split, and whenever RaceNet has no usable splits for that rival.
- **Rally** is your overall gap, meaning your overall gap going into the stage plus the current stage gap. It shows where you would stand overall if the stage ended at that split.

Your own row fills with the highlight colour and shows your stage time at the last split. The bottom line tells viewers whether you are gaining or losing places in the overall standings, such as `Up to P2 in the rally`, `Down to P5 in the rally`, or `Holding P4 in the rally`.

| After split 1 | At the finish |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-split-1.png" width="320" alt="The tower after split 1 of 4, showing the Stage and Rally columns"> | <img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-finished.png" width="320" alt="The tower at the finish of the stage with final gaps"> |

Gaps update only when you cross a split or finish the stage. Nothing is guessed between splits. When you cross a split, changed numbers flash once. A gap flashes green if you gained time on that rival since the previous split and red if you lost time, while your own stage time flashes white. Rows slide up or down when a gap changes sign.

### Rally order and stage order

By default, **Tower order** is set to **Rally time**. Rows sit in overall rally order, so every driver above your row is ahead of you in the rally.

If you set **Tower order** to **Stage time**, the rows sort by the **Stage** column instead. Each driver keeps their going-in rally place number in the white box, and the bottom line still counts rally places. A small orange arrow above the **Stage** or **Rally** heading shows which column the rows follow. On a rally's first stage and in Time Trial, both orders look identical.

### How club rally rivals are picked

Rivals are the drivers nearest you in the overall standings going into the stage who already have a finished result with split times on the current stage. On the first stage of a club rally, rivals are the fastest finishers on that stage so far.

RaceNet only records a driver's splits after they finish a stage, so the tower cannot compare you against anyone who has not finished it yet. Rivals stay fixed once picked for the stage. If a rival's split data arrives late, they join at the next split.

## Time Trial

In Time Trial, there is no overall rally total, so the tower shows one gap column titled **Gap** with the sort arrow over it. The top bar reads `TT` followed by the route name, or `Time Trial` until route names finish loading.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-time-trial.png" width="440" alt="The tower during a Time Trial run, showing one Gap column and the On pace for bottom line">

Rivals are the drivers nearest your own best time on that route, car class, and surface, taken from either the friends board or the board of everyone depending on your **Time Trial rivals** choice. If you have no saved time on that board yet, the tower picks the slowest drivers on the board it received.

The bottom line shows where your run sits on that board:

- Before the first split: `Your best: P2 of 6 friends`
- During the run: `On pace for P3 of 6 friends`
- At the finish: `This run: P5 of 6 friends`

Against **All players**, RaceNet sends only the 20 entries around your best time, or the fastest 20 if you have no time yet. If your run is faster or slower than all 20 of them, the tower cannot compute an exact place and appends a bound such as `P8 or better` or `P28 or worse`.

## Rally standings between stages

With **Rally standings** turned on, the top of the overall standings replaces the tower after the stage finish hold ends, or straight away if you retire. It stays on screen until your next stage starts.

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-standings.png" width="440" alt="Rally standings between stages showing the top drivers, their total time, gap to the leader, and your row below">

The top bar shows the rally's location, and the segments under it count the stages in the rally, filled for the ones you have finished. The line under those segments reads `Standings after SS1 of 6`, `Final standings` after the last stage, or `Stage times` before you have finished a stage in that rally.

The columns switch to **Time** and **Gap**, showing each driver's rally total and their gap behind the leader. If you sit below the top rows shown, your own row appears separated at the bottom. The standings refresh every 60 seconds while visible so late finishers appear automatically.

## When the tower stays hidden

The tower stays hidden in menus, shakedowns, game modes other than club rallies and Time Trial, and after a retirement unless **Rally standings** is on. It also stays hidden if WRC rival tower starts or connects partway through a stage that is already under way, because it cannot tell how many splits you already passed. It picks up normally on your next run.

If two or more of your clubs run an open rally on the exact same stage and car class at the same time and WRC rival tower cannot tell which one you are driving, it shows this notice in the tower's corner until you pin a club or the stage ends:

<img src="https://raw.githubusercontent.com/wiki/soend/wrc-rival-overlay/images/tower-notice.png" width="440" alt="The notice in the tower's panel reading More than one club fits this stage. Pin your club in WRC rival tower.">
