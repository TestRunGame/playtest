# Test Run 0.9.1

Rounds against the Station itself, weapons behind locks, steam in the corridors, suits in two colours, and seven languages.

**This is an alpha build.** The whole game can be played, but a lot will still change. Early Access on Steam will be the beta, and 1.0 the full release.

**Everybody in a lobby needs this same version.** No build of 0.9.0 was given out, so these notes cover everything since 0.8.0.

**Your settings start again from their defaults, and bans are gone.** Nothing from before 0.9.1 is carried over. Choose your settings,
your keys, your animal and your colour once more, and if you had banned somebody, ban them once more. Only the window may open as it
last was.

From now on they are kept in files that you can read and change: `player.json`, `pc.json`, and `bans.json` for the bans. They are in the
game's folder in `AppData\LocalLow\Bunco\Test Run`, on Linux in `~/.config/unity3d/Bunco/Test Run`.

## In short

- **Rounds without Anomalies:** 1 to 16 players work together against the clock, and the Station makes the trouble.
- **Weapon cabinets:** a keycard, a lock that may stick, and cables to put right. In each lies a stun pistol or a stun scattergun.
- **Burst steam pipes** block corridors. Push through and get hurt, go round, or shut the pipe.
- **Suits in two colours:** ten designs, chosen at a wardrobe or in the Lobby panel.
- **Seven languages,** and the scientists' glyphs as one more.
- **The host can kick and ban.**
- **Voices bounce off walls,** so you hear better where somebody is.
- **Bug reports and crash reports** that you copy with one click.

## How to start

1. Download the zip for your system, and unzip it into a **new** folder, not over the old game.
2. Start Steam and sign in. Then start `TestRun.exe` (Linux: `TestRun.x86_64`). Windows may say that it doesn't know the game,
   because it isn't signed. Steam shows it as Spacewar for now.
3. One of you clicks **Host Lobby**, presses `Tab` and invites the others. If the invite does nothing, send them the lobby's ID
   with **Copy ID**, and they click **Join Lobby**.
4. Press `R` when you are ready. A round with Anomalies needs three players.

**Only one or two of you?** In the `Tab` panel, set the Anomalies to **None**. The host then clicks **Start game** there: `R` alone
starts nothing with fewer than three. Once all are ready, the line at the top says so too.

**The Dev Tools are in this build.** `F8` opens them for everybody, and the host can change the whole round with them. For a fair
game, leave them shut.

## Rounds without Anomalies

- The host sets the Anomalies to **None**. From 1 player on, and with up to 16.
- **The Station makes the trouble:** gates shut or jam, valves turn back, the main switch falls, power panels overload and pipes
  let off steam. The lights dip and metal groans before a big one.
- **You put it right with your hands:** a pump beside each side of a jammed gate, a wheel at each pipe, a button at an overloaded
  panel, or the main switch.
- **Nobody is ever locked in,** and a finished task stays finished.
- **Blows push and take no health,** and there are no weapons and no keycards.
- **Numbered tests:** each one that you win opens the next, with less time and more trouble. From Test 3 on, some have a twist,
  shown as a symbol in the Lobby. With **Free** you choose the clock and the tasks yourself.
- If the clock runs out, the Station wins. If everybody gets away, the end screen has a star.

## Weapon cabinets and stun weapons

- **Five cabinets** hang in the corridors. Put a keycard in, and three bolts go back one after the other, 10 seconds each.
- Each bolt may stick. Then an alarm sounds, the wall maps show the cabinet, and somebody has to turn the cables until the power
  gets through. Several players can do it together.
- **The stun pistol** hits one player up to 20 metres away. **The stun scattergun** hits everybody close in front of it, and the
  whole Station hears it. The wall maps show for 20 seconds where it was fired.
- Whoever is hit loses health and all stamina, is slow for a few seconds and can't sprint or jump, but keeps what they hold.
- **Stand still to aim.** The mark on the screen shows where a shot can go. It gets worse when you walk, and much worse when you
  sprint or jump.
- **The shots are limited:** 6 to 12 in a pistol, 2 to 4 in a scattergun, shown on a small screen on the weapon. It can't be loaded
  again.
- Only half as many hammers, crowbars and laser scalpels lie around as before.

## The round

- **A round starts in the Lobby now:** after the countdown everybody is back in their own pod with empty hands, the doors shut, and
  you wake up in the same pod in the Station.
- **Steam:** when the main power comes on for the first time in a round with Anomalies, one or two pipes in the corridors burst, and
  up to three with eight players or more. Walking through costs about half your health, sprinting about a fifth. Turn the wheel
  beside it for 2 seconds to shut it.
- Anybody can also open a pipe with its wheel, and nothing shows who it was. There is always a way round.
- **The main switch:** the power goes off at once. When you switch it on, a light runs down a pipe first, and the Station's lights
  come on 2 seconds later.
- **Three more wall maps,** in the south, middle and north corridor.
- **The lockers are only furniture now.** Nothing can be put into them any more.
- **The Atrium's statue** is made of green marble, with new figures. The last one is a human.

## The Lobby and your suit

- **Ten suit designs.** All but the plain one have an extra colour, one of eleven. Choose them at the wardrobe in the washroom, or
  with **Customise** in the `Tab` panel.
- The main colour still says who you are: nobody else can be your animal in your main colour. Others can wear the same design.
- One manikin between the picker and the wardrobe shows you your whole outfit.
- **Your empty arms** hang at your sides now, as the others see them.

## Hosting

- **Kick** and **Ban** are on a player's card in the `Tab` panel, in the Lobby and during a round. A kicked player can come back at
  once. A banned one can't join your lobbies until you take the ban back under **Settings**, **Bans**.
- **Harder to cheat:** a guest's PC is no longer told where players are whom they can't see, and the host refuses messages that a
  normal game never sends. It doesn't stop every cheat, and the host's own PC still knows everything.

## Languages, controllers and sound

- **Languages:** English, German, French, Spanish, Italian, Brazilian Portuguese and Polish. The game starts in the one that you use
  in Steam. To change it, click the globe at the foot of the Settings. The translations were made by an AI, and no native speaker
  has read them yet. Tell us what sounds wrong.
- **Station Glyph** is in the same list. Everything is in the scientists' writing then.
- **Controllers:** the shoulder buttons switch the pages of the Settings, and the left button (X or Square) puts a slider back. The
  pictures of the buttons fit your controller: Xbox, PlayStation, Nintendo or Steam Deck. **Settings**, **Controls** can fix them.
- **Steam Deck:** the menus start larger there, and Steam's keyboard comes up for the lobby's ID.
- **Voices** bounce off walls, and a room gives them a little echo.
- **Voices are louder,** most of all those with a quiet microphone. The game learns in the first seconds how loudly somebody
  usually talks. Whispering stays quiet, and voices carry just as far as before.

## Speed

- More is made ready behind the loading screen, so that less has to be loaded in the middle of a round.
- **Potato** loads large textures at half size, to need less graphics memory. What you have to read stays sharp.
- Many models have fewer triangles, and should look the same.

## Mended

- When somebody takes something out, the others now see the hand go along.
- The pause menu counts the Test Subjects too, and name tags make way for the list of players.
- If the host's game crashes in the Lobby, the others read that the connection was lost, not that the host left.
- The view no longer drops a little as you step out of the pod.
- A jump right at the edge of a step is no longer lost.
- The seat belts on the ship look like belts.
- In Life Support, the rings round the latches go out when there is nothing left to do.
- At Resource Routing, no block turns before the wall shows the new pipes.
- At the confetti cannon in the Lobby, your hand closes on the grip.
- The lines in the Lobby panel change with the language at once.
- The host no longer reads that somebody disconnected who was refused and never in.
- Every tab of the Settings fits its word in every language.
- Put down in a narrow nook, a body's head sinks less far into the floor than before.

## Known problems

- On a Steam Deck, the right stick may count as a mouse. It is far too fast then, **Gamepad Look Speed** does nothing,
  and the screen shows keys. Try one of the **Gamepad** layouts in Steam's controller settings. We haven't checked yet that this
  helps.
- A Steam invite only works while your game is running. If nothing happens, ask for the lobby's ID and use **Join Lobby**.
- Looking down, you see your arms, but not the rest of your body.
- On weak PCs, a single long frame in the South Corridor during a meltdown.
- **Linux:** 0.8.0 ran on a Steam Deck. Nobody has played a round between Linux and Windows yet. Tell us how it goes.
- **Vulkan:** the game closed by itself once in our tests, on the way back to the Lobby after a round. That was before 0.8.0. We
  don't know that it is mended. Windows normally uses DirectX, the Linux version uses Vulkan by itself.
- A guest's game closed by itself once as a round began, in a test with two copies on one PC. We didn't find out why, and it hasn't
  come back.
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
3. Paste the text into a [new issue](https://github.com/TestRunGame/releases/issues/new/choose), with what you did and what happened.

**A crash:**

1. Start the game again. The Main Menu says "The game crashed last time."
2. Click **Copy crash report,** and paste the text into a [new issue](https://github.com/TestRunGame/releases/issues/new/choose), with what you were doing.

Both are one block of letters that fits into one post. It says which version and what kind of PC you have, the errors since the
start, and what you did in the last five minutes, also at tasks. There are no names, Steam IDs or folders in it. You can't read it
yourself, because it is locked. Only we can open it.

The Main Menu also has **Open logs**. Those files do have names and Steam IDs in them, so send them only if we ask for them, and
never where others can read them.
