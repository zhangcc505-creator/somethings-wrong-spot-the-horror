[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zhangcc505-creator/somethings-wrong-spot-the-horror/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zhangcc505-creator/somethings-wrong-spot-the-horror/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

Entered in [Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400) on make.fun. Run it: open `game/index.html` in a desktop browser, or `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` to hand it in.

# 👁 Something's Wrong — Spot the Horror

A horror spot-the-difference game. Two pictures sit side by side: the left
one is perfectly **NORMAL** — a cozy living room, a sunny kitchen, a kids'
bedroom — and the right one is **WRONG**, the same room with things hidden in
it that **should not be there**: the doll with a third eye, the teacup with
teeth, the face at the window.

Compare both pictures and click a wrong thing (on either side) and it
vanishes from the right-hand picture, ringed on both. But every time you remove one, there is a
chance something notices you back: a whisper, a flicker, eyes in the dark, or a
face where no face should be.

## How to play

Open `game/index.html` in a desktop browser. No install, no network.

- **Compare** the NORMAL picture (left) with the WRONG picture (right).
  **Click** anything that should not be there, on either picture. If you are
  right, it disappears from the right picture in a burst of dark particles,
  both pictures get a ring marker, and your combo grows. The counter shows
  how many wrong things remain.
- **Wrong clicks** cost 12 sanity. At zero sanity, the wrong things stay.
- **HINT** (or `H`) pulses around one remaining wrong thing on both
  pictures, −50 points,
  8-second cooldown.
- Clear all 5 rooms: Living Room, Sunny Kitchen, Kids' Bedroom, Office, and
  the Picnic at Dusk. Each hides 7–8 wrong things.
- `R` restart room · `M` mute · `Esc` pause · `Enter` start.

## The scare system

Every wrong thing you remove has a **35% chance** to trigger a scare: a
synthesized whisper, heartbeat or string screech (WebAudio, no audio files),
a glitch, lights flickering, eyes opening in the dark, or a full-screen pale
face for a fraction of a second. A room always contains at least one scare,
never more than three, and they never chain back to back.

⚠ Contains flashing images, sudden sounds and jump scares. The menu and pause
screen have **SCARES: OFF** for a calm game, plus a sound toggle.

## Tech

One self-contained `game/index.html`: canvas-drawn scenes and anomalies,
synthesized sound, zero external assets, works offline from `file://`.
