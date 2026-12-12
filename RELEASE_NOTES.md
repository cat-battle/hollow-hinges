# Hollow Hinges release notes

Newest first. Only the latest version is kept on the Releases page; this file keeps the
history. Your settings and levels carry over between versions unless noted.

## 0.20.1 (2026-12-12)

- **Shots go where you see them go.** Aiming at a close enemy's head or legs, or past it
  through its body, could miss, because shots hit it at its feet. Now a shot whose line
  crosses an enemy's body on screen goes to that enemy, so far more of your aimed shots land,
  up close most of all. This works with the mouse and the controller alike.

## 0.20.0 (2026-12-11)

- **A door home.** When a boss falls on the first or second stage, a second door grows beside
  the one to the next stage. It looks like the door you came in by and leads back to the
  Crossroads: walk through it to end the run and keep your teeth. Walk up to either door and a
  sign over it says where it goes.
- **Footsteps in the dark.** What hunts you outside your light can now be heard before it is
  seen: the nearest few make a soft sound with each step, on their side of the screen and
  louder as they close in. Corn rustles, little feet click, snow crunches, something drags
  its foot down the ward, the big ones thud, and ghosts whisper.
- **Reduce flicker** (Settings). Steady lights instead of strobes: power cuts, glitches,
  flickering lamps and signs hold an even light, lightning is softer, and the flashlight no
  longer sputters or stutters back on after the Banshee's scream.

## 0.19.0 (2026-12-11)

- **Walls cast shadows.** Pumpkins, lamps, light panels, your own glow and the flash of every
  shot now stop at walls instead of shining through them, and light up the wall faces they
  reach. The dark behind a corner is really dark now.
- **Half-seen at the edge of the beam.** A faint spill of light reaches past the flashlight's
  edge, so something standing just outside it shows as a dim shape.
- **An old torch.** Every so often the flashlight sputters for a moment, more often when you
  are badly hurt.

## 0.18.0 (2026-12-11)

- **A third choice at the shrine: a curse.** Take it instead of the gift or the relic and the
  next stage is played at two higher dread levels (tougher enemies, hits that hurt more, bigger
  crowds), but everything it pays in teeth, kills and the clear bonus alike, is worth 75% more.
  It lasts that one stage, shows **CURSED** by the stage counter, and is kept if you quit and
  continue the run.

## 0.17.0 (2026-12-11)

- **A shrine beside each boss door, and a relic from every boss.** When a boss falls on a run (all
  but the last), a shrine stands beside the door to the next stage. Walk into its circle and
  the game stops on a choice: *a gift* (pick one of three perks, for 30% of your max health) or
  *the boss's relic*, which is free but has a drawback and lasts the rest of the run. Leave
  with B / Esc, or just walk on to the door. Each boss leaves its own:
  - **Mr. Giggles, the Red Nose:** kills pop a blast of confetti that hurts what is near. Enemies
    notice you from 40% farther.
  - **The Mother, the Brood Heart:** the hinge oil can refills twice as fast. -20% max health.
  - **The Broodmother, the Spinneret:** a dash leaves webs that slow enemies. Smaller flashlight.
  - **Bad Santa, the Lump of Coal:** what you hit burns. -10% move speed.
  - **The Banshee, the Wail:** a dash stops what it passes through in its tracks. The hinge oil
    heals half as much.
  - **Gnash, the Tusk:** +60% bat damage and knockback. -30% magazine size.
  - **The Surgeon, Second Opinion:** heal 5 HP per kill. -25% max health.
- **A run summary.** After a run's death or victory screen, A / Enter opens a page on how the
  run went: each stage with its time and kills, what killed you and what hurt you most, your
  build (level, health, guns, every perk and relic you took) and the totals. The feel rating moved
  there, so you can rate the run after reading it. B skips straight back to the Crossroads.

## 0.16.0 (2026-12-10)

- **Help us measure the game: a play log.** Every run you play is now written, one line per
  stage, to a file called `runs.jsonl` in the game's settings folder: how long each stage took,
  the damage you took and from what, what killed you, the perks you picked, the boss fight, and
  a path of your health over time. It stays on your computer; nothing is sent anywhere. To help
  test the game, press SETTINGS, then OPEN PLAY DATA FOLDER, and send `runs.jsonl` to the
  person who gave you the game.
- **How did it feel?** The death and victory screens of a run ask for a rating from 1 to 5
  (LEFT/RIGHT or the number keys) and an optional note: too hard, too easy, too slow or unfair.
  Skipping it is fine; A / Enter goes on without rating.
- **Mark this moment.** The pause menu has MARK THIS MOMENT during a stage (F2 on a keyboard)
  for when something felt wrong. The log keeps the time and place.

## 0.15.0 (2026-12-09)

- **A balance report for testers.** `scripts/balance.sh` in the source plays whole runs with the
  built-in autoplayer and prints win rates, run times and teeth per dread level. For the game
  itself, `--report` prints one result line when a run ends, and `--no-render` runs without
  drawing, much faster. Nothing changes in normal play.

## 0.14.3 (2026-12-09)

- **`--help` and `--version`.** Run the game from a terminal with `--help` to see its options,
  or `--version` for the version, without opening the window. An option the game doesn't know
  now prints an error instead of starting the game.

## 0.14.2 (2026-12-08)

- **Tidier door effects.** The dust around the cave's door is smaller, and the hospital door's
  mist is now green so it no longer looks like the cave's.

## 0.14.1 (2026-12-08)

- **Every door arrives its own way.** The door that grows in the boss room now kicks up
  something of its theme: straw on the farm, sparks and steam on the ship, rock dust in the
  cave, snow at Christmas, glitching light in the neon level, confetti at the zoo and mist in
  the hospital.

## 0.14.0 (2026-12-08)

- **A door out of the boss room.** When a boss falls on a run, a door grows where it died,
  dressed as the next stage's door at the Crossroads, and you walk through it. The stage
  screen between stages is gone; the last boss's door leads to the end of the run.
- **Leave a run with ESC.** After a boss, the pause menu's LEAVE THE RUN, KEEP THE TEETH
  takes you back to the Crossroads with the teeth you earned (no win, no new dread level).
- **Quit and resume a run.** Closing the game mid-run saves it; CONTINUE RUN in the Crossroads
  menu replays that stage from its start. Starting a new run asks first.
- **Music and sound-effect volume** are separate sliders in the settings.

## 0.13.2 (2026-12-08)

- **Nothing changes in play.** The boss, player, weapon and per-frame game code was reorganised
  into smaller pieces so new bosses, weapons and moves are easier to add. Runs behave exactly as before.

## 0.13.1 (2026-12-08)

- **Weapon names appear where they should.** The name of a gun lying on the ground now floats
  above it, instead of off toward the top left of the screen (sometimes over your health bar).

## 0.13.0 (2026-12-07)

- **Runs.** Each visit to the Crossroads, three doors are marked I, II and III. Door I starts
  tonight's run: those three levels back to back, each ending in its boss. Your level, perks,
  weapons and ammo carry over, you get half your health back between stages, and the enemies
  get tougher. Dying ends the run: there are no second tries.
- **Teeth and the crow.** Everything you kill in a run pays teeth, bosses pay a bonus, and you
  keep them even if you die or quit. Trade them to the crow on the signpost for things that
  last: the special perks, a shotgun or machine gun to start with, more health, more teeth.
- **Dread.** Winning a run opens the next level of dread, up to 5. Each one makes the night
  harder and pays more teeth.
- **The special perks now start locked.** Buy each from the crow to add it to the level-up draw.
- **Only door I opens.** You can no longer pick any level from the Crossroads. Your own levels
  are played from the editor (F5).
- **See what is behind the walls.** Walls in front of nearby enemies now fade, and low things
  such as boulders stay solid, so they no longer turn into obstacles you can't see.
- **A won fight stays won.** After a boss takes the final blow, a leftover shockwave or acid
  puddle can no longer kill you.

## 0.12.0 (2026-12-06)

- **Every boss has a move of its own.** Mr. Giggles juggles bombs. The Mother sweeps a stream
  of acid across the arena. The Broodmother snares you with a web and reels you in (dash to
  tear it). Bad Santa drops a line of presents on you. The Banshee's scream kills your
  flashlight. Old Gnash pounces three times in a row. The Surgeon cuts the power and charges
  out of the dark. Below half health each one gets nastier.
- **The arenas fight back.** Knives close in from the edge of the big top, acid drips from the
  hive's vents, egg sacs fall and hatch, a blizzard shoves you about, dead signs arc to ground
  where you stand, things snap at you through the bars of the lion pit, and sedative gas fills
  the operating theatre. A red ring or line on the ground always shows where a hit will land.
- **Seven special perks**, tagged SPECIAL in gold, each taken once a run: Blast Dash (your dash
  leaves an explosion), Tactical Roll (dashing reloads your weapon), Piercing Rounds, Ricochet,
  Home Run (shots you bat back explode), Frenzy (kill combos speed up your feet and trigger)
  and Spite (getting hurt sets off a blast around you).
- **Kill combos pay out.** From the third kill in a chain, each kill gives 10% more XP, up to
  double, and every fifth kill takes 4 seconds off your hinge oil refill.
- **Heavier hits.** The world holds for a few frames when the bat connects, when something big
  dies, when you get hurt and when a boss goes down.

## 0.11.2 (2026-12-06)

- **Death screen mouse.** Moving the mouse over RESTART or BACK TO HUB now highlights it, as
  in the other menus.
- **The corn maze always has a way through.** If a generated maze ever leaves the big top cut
  off, the game now cuts a path to it instead of handing you a level you can't finish.
- **Stricter level files.** A level file with a mistake in it (a bad number, an unknown theme
  or boss, a start point outside the map) is now rejected, naming the line, instead of
  loading with wrong values.
- Tidying and new automated checks behind the scenes. Nothing else about how the game plays
  has changed.

## 0.11.1 (2026-12-06)

- **Settings menu clicks.** Clicking the "<" arrow on a setting (to turn the volume down, for
  example) now does what it says. It used to turn the value up, because the click was judged
  against the middle of the screen instead of the arrows themselves.

## 0.11.0 (2026-12-05)

- **A closer view.** The camera now sits nearer the action by default, with more detail in the
  grass and stonework, and thinner lines, sparks and text that stay crisp at the new scale.
  The camera stays locked on you.
- **Zoom.** Pull the view back or push it in with Ctrl + mouse wheel or `-` / `=` on the
  keyboard, or by clicking the right stick (R3) on a controller. The default is the closest
  view; your choice is remembered.
- **Boss fights keep the boss in frame.** The view nudges toward the boss and pulls back a
  little during the fight, so you can see what's coming.

## 0.10.1 (2026-12-05)

- **A smaller kill combo.** The combo counter now sits in the bottom-right corner, just above
  the kills line, in a small gold font, instead of taking over the middle of the screen.
- The README now mentions the screen shake setting.

## 0.10.0 (2026-12-05)

- **Restart straight from the death screen.** Dying now offers RESTART and BACK TO HUB.
- **Boss health bar.** A bar at the top of the screen shows the boss's name and health,
  shifting from green through yellow to red, flashing when you land a hit.
- **Kill combos.** Chain kills within a couple of seconds and a gold multiplier appears on
  screen. Your best combo is shown at the end of a run.
- **Damage numbers** float up from enemies when you hit them.
- **Five new perks:** Iron Grip (less weapon spread), Scavenger (more ammo from pickups),
  Adrenaline (faster when hurt), Last Stand (more damage when hurt) and Juggernaut (less
  knockback).
- **Weapons run dry gracefully.** When your current weapon is completely empty, the game
  switches to one that still has ammo.
- **Weapon names** appear above shotgun and machine gun pickups you don't own yet when you
  get close.
- **Low-health vignette.** The screen edges pulse red when you're badly hurt.
- **Enemies on the minimap**, in the parts of the maze you have explored. Bosses show larger.
- **Accuracy** is shown on the victory and death screens.
- **Screen shake setting** (0 to 100%) in the settings menu.
- **Cleared levels are remembered** between sessions, so the candles stay lit.

## 0.9.0 (2026-12-04)

- **A new level: Mercy General.** A seventh door has appeared at the Crossroads: emergency
  swing doors under a sign that can't keep its R lit. Behind them is a hospital under
  quarantine, and the patients are not well.
- **Zombies.** Shamblers lurch at you and bite, and they don't always stay down: finish them
  while they're on the floor. Some of the bodies you pass are only playing dead. Crawlers drag
  themselves along and grab your ankles. Nurses keep their distance and throw sedative syringes
  that slow you down. Bloaters vomit bile, and burst when they die, so don't kill one up close.
- **A new boss: The Surgeon.** He is waiting in the operating theatre with a bone saw, a head
  mirror and two extra arms he stitched on himself. He throws scalpels, charges with the saw,
  and calls in patients he was saving for later.
- **The building fights back.** Curtains hide whatever is standing behind them. Biohazard
  spills slow you down. Every so often the power fails, and you have only your flashlight and
  the red emergency lights until the generator comes back.

## 0.8.0 (2026-12-04)

- **A new level: The Menagerie**, a zoo whose animals have gone wrong, with Old Gnash the
  lion as its boss.

## 0.7.0 (2026-12-04)

- **Hinge oil**, your own heal. Press H (or click the left stick, L3) to get back 40% of your
  health over a moment; the can then takes 25 seconds to refill. A small can by the health bar
  shows how full it is, and a tip explains it the first time you're hurt.

## 0.6.1 (2026-12-04)

- On Linux the game is now run as `./hollowhinges` instead of `./topdown`. No gameplay
  changes.

## 0.6.0 (2026-12-04)

- **Difficulty setting** (Easy, Normal, Hard) in Settings, remembered between sessions.

## 0.5.1 (2026-12-04)

- The licence now names Battle Cat Games as the copyright holder. No gameplay changes.

## 0.5.0 (2026-12-04)

- Volume and fullscreen are remembered between sessions.

## 0.4.0 (2026-12-04)

- **Loading screen** with the Battle Cat Games studio card.
- **Settings menu** with volume, fullscreen and the controls list.

## 0.3.0 (2026-12-04)

- **App icon:** a crooked door on big iron hinges in front of a full moon.
- **Windows installer** (`.msi`): installs per user with no admin rights, adds Start menu
  shortcuts for the game and the editor, upgrades older versions in place and uninstalls
  cleanly from Settings > Apps.
- Levels you make in the editor are saved in your own folder, so they survive upgrades.

## 0.2.0 (2026-12-01)

- First standalone builds for Linux and Windows, including the level editor.
