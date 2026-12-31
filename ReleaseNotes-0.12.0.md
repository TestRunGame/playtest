# Test Run 0.12.0

Emotes, a ping, and blue light on everything you can use.

**This is an alpha build.** The whole game can be played, but a lot will still change. Early Access on Steam will be the beta, and 1.0 the full release.

**Everybody in a lobby needs this same version.** Your settings and bans from 0.11.0 stay as they are.

## In short

- **Six emotes** on a wheel: hold `Q`.
- **Ping:** click the middle mouse button to show others the exact spot you look at.
- **Blue is for using:** buttons and handles are blue, and what you can use right now glows from white to blue.
- **Doors** open with a one-handed item in your hand.
- **Voices on a device of their own,** for headsets with two outputs (Windows).
- **Fast turns look smoother,** with a light blur that you can switch off.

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

## Showing others what you mean

- **Emotes:** Wave, Shrug, Laugh, Clap, Not me and Suspicious. Hold `Q` (gamepad: right shoulder), point at one and let go. They work in the Lobby and in the round. With an item in your hand you can't clap, and with both hands full there are no emotes.
- **Ping:** the middle mouse button (gamepad: press the right stick) puts a pin with your animal's head on the spot, for 4 seconds. Only those get it who could hear you and could see that spot themselves.

## The round

- **What you can use lights up:** a line of light round it goes slowly between white and blue. It only lights up when a click would work, also when your hands are full.
- **A one-handed item stays in your hand** when you open a door or press a plain button. For a two-handed item or a body, you still need to put it down first.
- **The laser scalpel is a probe now,** and the end screen has milder words.
- **The scientists have their own numbers,** on the screens in Security and elsewhere.

## Joining

- **If Steam doesn't work,** the game says so plainly, and **Try Again** works once Steam is running.
- **Different versions:** the message says who has to update, you or the host.
- **With a gamepad,** full lobbies in the list can be reached too.

## Settings

- **Voice Output,** under **Settings**, **Audio & Voice**: on Windows, voices can play on another device than the game. If that device is gone, they play with the game, and go back when it is there again.
- **Motion Blur,** under **Settings**, **Video**: Off, Light or Medium. It starts on Light and only blurs while you turn. Your hands stay sharp. **Potato** never has it.

## Mended

- **Quit Game** and **Leave Session** take a double click.
- The skin of the arm keeps its shape when you point or give a thumbs up. The suits' colours end at the seams.
- **On Potato,** the power distribution and other models look right from a few metres away.
- The vents on the doors no longer flicker as you walk past.
- Jumps are no longer lower at a low frame rate.
- **Other languages:** some lines that stayed English are translated now.
- **Steam Deck:** it shows the Deck's own buttons from the first picture on.

## Known problems

- **Steam Deck:** without the template **Gamepad** (see How to start), the right stick counts as a mouse. It is far too fast then, and
  **Gamepad Look Speed** does nothing.
- **Linux and Steam Deck:** nobody has played a whole round of this version there yet.
- **Steam Deck in Desktop Mode:** in 1 of 24 starts the game stayed on a grey screen. Start it again. In Gaming Mode it didn't happen
  in 20 starts.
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
