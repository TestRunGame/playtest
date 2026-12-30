# Test Run 0.11.0

A list of open lobbies, a Station that really explodes, and characters who look at whoever is speaking.

**This is an alpha build.** The whole game can be played, but a lot will still change. Early Access on Steam will be the beta, and 1.0 the full release.

**Everybody in a lobby needs this same version.** Your settings and bans from 0.10.0 stay as they are.

## In short

- **Join Lobby** now lists the open lobbies that you may join.
- **The Station explodes** if the meltdown runs out and nobody has launched the ship.
- **Eyes:** the characters look at the closest player who is speaking.
- **Status lights** on tasks fill up as you get closer to done.
- **Reduced flashing** also covers the ship's takeoff now.
- **A Steam picture of every round,** if you switch it on.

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

## Getting into a lobby

- **The list** in **Join Lobby** shows the host's name, how many are in, the Anomalies and the time your messages take. **Refresh** looks again.
- **Private lobbies are never in it.** Lobbies for **Friends Only** are there only for friends of somebody inside.
- **A round that is running** is marked and stands below the lobbies that wait. If you join it, you come in as a body.
- **Full lobbies** are grey. **Hide full** takes them away.
- Codes, invites and **Rejoin** work as before.

## The round

- **Meltdown:** everybody sees the Station from outside as it explodes, and then the end screen. The ship stays where it is.
- **If the air runs out,** nothing explodes. That is as before.
- **Status lights:** on tasks with several steps the light is a bar that fills up. Blinking, colours and the solid green at the end mean the same as before.
- **Eyes** go to the closest speaker in front of a character, with no wall in between, and only if that character could hear them. They show nothing that the ears don't know.

## Settings

- **Round Screenshots,** under **Settings**, **Video**: Steam keeps a picture of the end screen after every round. It is off until you switch it on. Whoever leaves the end screen early gets no picture.
- **Reduced flashing:** the ship's takeoff and the Station's explosion are calm now. The camera stands still, and there are no sparks.

## Mended

- The button of the drinking fountain in the Lobby can be pressed, and water runs.
- With more than four players, the lines of the end screen come up one after the other.
- The host's game no longer keeps a small leftover at every change between Lobby and Station.
- The Windows files no longer name a folder of our PC.

## Known problems

- **Steam Deck:** without the template **Gamepad** (see How to start), the right stick counts as a mouse. It is far too fast then, and
  **Gamepad Look Speed** does nothing.
- **Linux and Steam Deck:** an earlier build of this version started on a Steam Deck and joined a lobby from Windows. Nobody has played a whole round there yet.
- **Steam Deck in Desktop Mode:** in 1 of 24 starts the game stayed on a grey screen. Start it again. In Gaming Mode it didn't happen
  in 20 starts.
- **The list of lobbies:** in one test, Steam didn't find a reopened lobby for 40 seconds. If a lobby is missing, wait a moment and
  press **Refresh**, or type its code.
- **On Potato,** the vents on the doors flicker as you walk past, and the power distribution looks rough until you stand in front of it.
- **Looks:** the skin of the arm folds when you point or give a thumbs up, the edge of the suit's V-neck looks torn, and the colour of
  some suits ends beside the seam.
- **Blue buttons** hardly light up when you look at them.
- **Quit Game** and **Leave Session** don't take a fast double click. Click once, wait a moment, and click again.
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
