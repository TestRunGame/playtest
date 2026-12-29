# Test Run 0.10.0

Two new machines in Security, a short code to get into a lobby, a way back in after a crash, and a Steam Deck that joins in.

**This is an alpha build.** The whole game can be played, but a lot will still change. Early Access on Steam will be the beta, and 1.0 the full release.

**Everybody in a lobby needs this same version.** Your settings and bans from 0.9.1 stay as they are.

## In short

- **Lobby codes:** five letters and digits instead of an 18-digit number.
- **Rejoin** leads you back into the lobby after a crash or a lost connection.
- **The Tannoy:** hold the bar, speak, and the whole Station hears you.
- **The weapon charger** fills up stun weapons again.
- **Deaths stay secret:** a guest's PC only learns of a death once its player sees the body.
- **Streamer Mode** hides the lobby code on your screen.
- **Steam Deck:** its own button pictures come first, and it works with Windows players in one round.
- **Faster:** the game starts sooner and needs less of your PC.

## How to start

1. Download the zip for your system, and unzip it into a **new** folder, not over the old game.
2. Start Steam and sign in. Then start `TestRun.exe` (Linux: `TestRun.x86_64`). Windows may say that it doesn't know the game,
   because it isn't signed. Steam shows it as Spacewar for now.
3. One of you clicks **Host Lobby** and presses `Tab`. Read out the code, or invite the others. They click **Join Lobby** and type
   the code.
4. Press `R` when you are ready. A round with Anomalies needs three players.

**On a Steam Deck:** add `TestRun.x86_64` to Steam as a non-Steam game, not the program in the folder `Game`. Then, once: press the
Steam button, open the controller settings and choose the template **Gamepad**. Without it, some buttons do the wrong thing. If
nobody hears you, look whether the microphone is switched on in the Deck's own settings, under Audio.

**Only one or two of you?** In the `Tab` panel, set the Anomalies to **None**. The host then clicks **Start game** there.

## Getting into a lobby

- **The code** is in the `Tab` panel. It doesn't matter whether you type capitals.
- **Friends Only** lets in the friends of everybody inside, not only the host's.
- **Private:** only with the code or an invite from the game.
- **Rejoin** is in the message about the lost connection and on top of **Join Lobby**. It shows for as long as that lobby is open.
- **If you can't get in,** the game says why: the lobby is full, it's only for friends, or you are banned there.
- **After a kick** you can come back in every way that is open to others. **A ban** counts in every lobby of that host.
- **Streamer Mode,** under **Settings**, **Video**: codes show as five dots. Hold **Show** to see yours, or copy it without showing it.

## Security

- **The Tannoy** stands on the south wall. Hold the bar with an empty hand and talk, for up to 10 seconds. Everybody hears a chime,
  your words and another chime. Nobody is told who spoke. Then it needs 3 minutes, and it only works on main power.
- **The weapon charger** stands beside it. Left click puts a stun weapon in and takes it out. An empty one is full after a good minute
  and a half, and you needn't stay. But anybody can take it.

## The round

- **Who knows of a death:** only those who have seen the body, and the dead. The other PCs aren't told either, so a changed game can't
  show it. The host's PC still knows of every death.
- **Reviving is harder:** the needle gets faster with each hit.

## Settings, controllers and sound

- **Test Microphone** is as loud now as your voice is in a round.
- The microphone's gate is called **Noise Gate** and says **Off** all the way to the left.
- **Button pictures:** Steam Deck, Xbox, PlayStation or Nintendo. **Automatic** knows a Steam Deck.
- **Linux:** the display mode is **Fullscreen** or **Windowed**. The list of microphones no longer has what your PC plays.
- **Leave Session** and **Quit Game** always ask first.

## Mended

- A Fuel Container that was thrown into a pump can be picked up again.
- From pointing to a thumbs up, the arm stays up.
- The Map row is gone as long as there is only one map.
- The benchmark says which button cancels it, also with a controller.

## Speed

- The game starts about a second faster and needs about a tenth less of the processor's time. On our laptop it also takes about
  300 MB less memory.
- The single long frame in the South Corridor during a meltdown didn't come back when we measured again.

## Known problems

- **Steam Deck:** without the template **Gamepad** (see How to start), the right stick counts as a mouse. It is far too fast then, and
  **Gamepad Look Speed** does nothing.
- **Linux and Steam Deck:** an earlier build of 0.10 played whole rounds on a Steam Deck. This build has its files in another order, and
  nobody has started it there yet. The same goes for the Deck's button pictures, the full screen and the list of microphones.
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
  play, take care, and tell us if something flashes faster. In 0.10, reduced flashing doesn't cover the ship's takeoff
  at the end of a round, which has two bright flares. This is fixed in 0.11.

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
