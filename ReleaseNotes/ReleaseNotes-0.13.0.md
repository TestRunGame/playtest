# Test Run 0.13.0

Hands up, a handful of faults mended, and a lot of tidying up inside.

**This is an alpha build.** The whole game can be played, but a lot will still change. Early Access on Steam will be the beta, and 1.0 the full release.

**Everybody in a lobby needs this same version.** Whoever still has 0.12.0 can't play with you, and the game says who has to update. Your settings and bans from 0.12.0 stay as they are.

## In short

- **Hands up:** press `F`, and your hands stay up until you take them down. What you hold drops.
- **Your headset comes back:** pulled out and plugged in again, it is your microphone again.
- **Reduced flashing** also covers the screens at the Security desk now.
- **No statistics for Unity:** the engine's own switch for them is off.

## How to start

1. Download the zip for your system, and unzip it into a **new** folder, not over the old game.
2. Start Steam and sign in. Then start `TestRun.exe` (Linux: `TestRun.x86_64`). Windows may say that it doesn't know the game,
   because it isn't signed. Steam shows it as Spacewar for now.
3. One of you clicks **Host Lobby**. The others click **Join Lobby** and pick it from the list, or type the code that the host sees
   after pressing `Tab`. You can also invite them.
4. Press `R` when you are ready. A round with Anomalies needs three players.

**On a Steam Deck:** add `TestRun.x86_64` to Steam as a non-Steam game, not the program in the folder `Game`. Then, once: press the
Steam button, open the controller settings and choose the template **Gamepad**. Without it, some buttons do the wrong thing. If
nobody hears you, look whether the microphone is switched on in the Deck's own settings, under Audio.

**Only one or two of you?** In the `Tab` panel, set the Anomalies to **None**. The host then clicks **Start game** there.

## Hands up

- **Press `F`** (gamepad: left on the d-pad) to put both hands up, and again to take them down. It works in the Lobby and in the round.
- **What you hold drops at your feet,** also a two-handed item or a body. Your pocket stays as it is, and nobody is told what is in it.
- **They stay up** while you walk, look, talk, ping and crouch.
- **They come down** when you use something, swap hand and pocket, point, hit, sprint or jump, and when you are hit.
- **It takes the place of the emote Not me,** so five emotes are left on the wheel: Wave, Shrug, Laugh, Clap and Suspicious.
- The dead still switch their camera with the same key. If you had given `F` to something else, hands up has another key: look under **Settings**, **Keys**.

## Mended

- **Microphone:** if the one you chose was gone for a moment, the game stayed with another one until you chose it again or started the game anew. Now it looks for yours every few seconds. Meanwhile the settings show it in red.
- **Reduced flashing:** at the Security desk, the static on empty screens and the specks round the model of the Station stand still, and a change of camera no longer flashes.
- **A guest whose game or connection hangs while they sprint** no longer pays for it with all their stamina and then their health. Before, about a quarter of a minute of it was deadly.
- **A host who loses Steam in the Lobby** is no longer left in one that nobody can join. Once Steam is back, the game goes to the Main Menu if the lobby is lost, and you can host again.
- **The sleep pod of somebody who left** is no longer shut for some players while somebody is in it.
- **Dots in the corners:** the shade in corners and along edges no longer flickers in small dots. It is about as dark as before.
- **Bug reports** also name your graphics driver now.

## What the game sends

Unity, the engine that the game is made with, can collect statistics about a player's PC, and that is switched on by default. In 0.12.0 and
before we had left it on. It is off now. We watched 0.12.0 and a trial of 0.13.0 in the Main Menu for one to three minutes at a time, and saw
neither of them connect to Unity. What we can't see that way is a lobby, a round, and the Linux version.

## Inside

You shouldn't notice any of this. If something looks or works differently from 0.12.0 and isn't named above, please tell us.

- **Less code:** what nothing used is gone, such as an old mirror, and many things that were written several times are written once.
- **Items and doors** are each made from one shared template now, so a mend reaches all of them.
- **Our own checks are stricter:** a build for players stops by itself if it holds something that players shouldn't get.
- **Speed:** on our fast PC, 0.13.0 is as fast as 0.12.0: 138 pictures a second, which is that PC's own limit, in all 50 places and moments that we measured.
- **Speed on a laptop** with built-in graphics (Intel Arc, 1920 x 1200, 16 players): about as fast as 0.12.0 too. On **Medium** both usually made 91 pictures a second, and about 66 in the slowest place. On **Potato** it was 156 against 161 in 0.12.0, and 112 against 106 in the slowest place. That was one run each, and the laptop got warm, so such small differences say nothing.
- **Gone:** three items that nobody could ever get, with their sounds, and three background sounds that nothing played. The characters in the **Benchmark** carry other things now, so its results can't be compared with those of 0.12.0.

## Known problems

- **Steam Deck:** without the template **Gamepad** (see How to start), the right stick counts as a mouse. It is far too fast then, and
  **Gamepad Look Speed** does nothing.
- **Steam Deck in Desktop Mode:** in 1 of 24 starts the game stayed on a grey screen. Start it again. In Gaming Mode it didn't happen
  in 20 starts. That was with 0.10.0, and nothing was changed about it.
- **The list of lobbies:** in one test, Steam didn't find a reopened lobby for 40 seconds. If a lobby is missing, wait a moment and
  press **Refresh**, or type its code.
- A Steam invite only works while your game is running. If nothing happens, ask for the lobby's code and use **Join Lobby**.
- Looking down, you see your arms, but not the rest of your body.
- **Vulkan:** the game closed by itself once in our tests, on the way back to the Lobby after a round. That was before 0.8.0. We
  don't know that it is mended. Windows normally uses DirectX, the Linux version uses Vulkan by itself.
- A guest's game closed by itself once as a round began, in a test with two copies on one PC. That was before 0.9.1. We didn't find
  out why, and it hasn't come back.
- Tails don't avoid walls and furniture. In a sleep pod the Cat's and the Mouse's go through the back wall, and if you crouch
  while you carry one of them, its tail goes into the floor.
- A body can lie up to half a metre apart on two PCs for about 2 seconds after a death.
- Put down in a narrow nook, a body may stay leaning upright. We saw it in 1 of 20 falls.
- What you throw at the wall of pipes in Engineering can get stuck in one.
- On emergency power, the amber lamps shine through some walls as spots.
- If the game runs badly, choose a lower quality first, down to **Potato**: Settings, Video, Quality.
- The screen flashes with the alarm, when you are hit, and in the explosion. It should never flash more than three times a
  second, but nobody has measured that on a screen yet. If flashing lights can harm you, turn on reduced flashing before you
  play, take care, and tell us if something flashes faster.

## Not tested yet

- **Linux and Steam Deck:** nobody has played this version there.
- **A round with three or more people,** and one with Anomalies among them.
- **Hands up between two PCs over Steam.** We tried it with two copies of the game on one PC.
- **A real headset** that is pulled out while somebody listens, and **a real network cable** pulled out of the host's PC. We tried both only with made-up failures.

All numbers of the weapons, the steam and the rounds without Anomalies are first guesses. Tell us what was fun and what wasn't.

## If something goes wrong

**A bug:**

1. During a round, open the menu with `Escape` and click **Mark a bug** as soon as you see it. That remembers the moment.
2. Click **Copy diagnostics,** there or in the Main Menu. Do it before you close the game.
3. Paste the text into a [new issue](https://github.com/TestRunGame/playtest/issues/new/choose), with what you did and what happened.

**A crash:**

1. Start the game again. The Main Menu says "The game crashed last time."
2. Click **Copy crash report,** and paste the text into a [new issue](https://github.com/TestRunGame/playtest/issues/new/choose), with what you were doing.

Both are one block of letters that fits into one post. It says which version and what kind of PC you have, the errors since the
start, and what you did in the last five minutes, also at tasks. There are no names, Steam IDs or folders in it. You can't read it
yourself, because it is locked. Only we can open it.

The game's own log files do have names and Steam IDs in them, so send them only if we ask for them, and never where others can
read them.
