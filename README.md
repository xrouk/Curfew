# Curfew

A shutdown timer for Windows. The time left is spelled out in the lit windows of a building, and the city around it goes dark as time runs out.

![Curfew with 1 hour 30 set on the building, ready to start](docs/ready.jpg)

The word comes from *couvre-feu*, the evening bell that told people to put out their fires.

## Install it

Get `Curfew-Setup.exe` from the [latest release](https://github.com/xrouk/Curfew/releases/latest), or `Curfew.exe`, which works without installing. It is not code-signed, so Windows may warn about an unknown publisher: click **More info**, then **Run anyway**. It does not ask for an administrator and downloads nothing. It needs 64-bit Windows 10 or 11 with WebView2, which Windows 11 always has.

## Four skies

| | |
|---|---|
| ![Nighthawk: a red city at dusk with a crescent moon](docs/nighthawk.jpg) | ![Monsoon: a purple city in the rain](docs/monsoon.jpg) |
| **Nighthawk** | **Monsoon** |
| ![Snowfall: a pale city in falling snow](docs/snowfall.jpg) | ![Aurora: green northern lights behind the city](docs/aurora.jpg) |
| **Snowfall** | **Aurora** |

## Use it

Set the time on the building (scroll, drag or type on the digits), pick what happens, and press **Start**.

| When | |
|---|---|
| After a time | A countdown of up to 100 hours |
| At a time | The next time the clock shows it |
| When I'm away | Nobody has touched the PC for a while, and no sound is playing |
| When an app closes | A render, a game update, a long copy |
| When downloads finish | The network has been quiet for a few minutes |

Then it shuts down, restarts, sleeps, hibernates, signs out or locks. Hibernate is only listed where the PC can do it.

- **It is a normal shutdown.** Apps are asked to close, as with Start > Shut down, and one with unsaved work can stop it. Curfew names windows that look unsaved beforehand. *Close everything* in Settings forces it instead, which loses unsaved work.
- **Final countdown.** A card in the corner (or the full screen) with a bell, a button for 10 more minutes, and Cancel.
- **Fade the sound out** over the last minutes, for falling asleep to something. The volume goes back up once everything has closed.
- **Weekly times**, each with its own days and action. One can be skipped without turning it off.
- **Small window** that stays on top, and a tray icon whose windows go dark with the time.
- **Shortcuts** while a timer runs: Ctrl+Alt+F10 adds 10 minutes, Ctrl+Alt+F12 cancels.
- **About**, at the top of the window, can check for updates and install them by itself. It only asks GitHub when you press the button, and only installs what is signed with the key below.
- **A test run** in Settings goes through everything and leaves the PC on.

<img src="docs/mini.png" width="276" alt="The small window: a little building showing the time left"> <img src="docs/card.png" width="400" alt="The final countdown, with buttons for 10 more minutes, Cancel and Open">

*The small window, and the card of the final countdown.*

If the PC was asleep when the time came, nothing happens when it wakes up.

Closing the window keeps a running timer going in the tray. Quitting from the tray cancels it.

## From a shortcut or script

    Curfew.exe --in 1h30m
    Curfew.exe --at 23:30 --then sleep
    Curfew.exe --add 10m
    Curfew.exe --cancel

`--then` takes `shutdown`, `restart`, `sleep`, `hibernate`, `sign-out` or `lock`. `--tray` starts it without a window. `--test` makes every timer a test run until Curfew is closed.

Settings, weekly times and history are in `%APPDATA%\Curfew`.

## Check your download (optional)

Releases are signed with [Minisign](https://jedisct1.github.io/minisign/). Put the `.minisig` file next to the app, then run this in the same folder:

    minisign -Vm Curfew-Setup.exe -P RWQ9bjPMRHW04jNxwyYVgj0fC3pnvl5ZGeBQsmjgCikin5GqRhwuuZo3

It should say `Signature and comment signature verified`. The same key is in [minisign.pub](minisign.pub).

## Licence

Curfew is free to download and use, but it is not open source: the source code is not published, and all rights are reserved. The Barlow fonts are by The Barlow Project Authors, under the [SIL Open Font License](https://openfontlicense.org).

Made by Rouk using Claude.
