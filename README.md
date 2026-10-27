A pseudo-3D dodging game for the Flipper Zero. A guy runs flat out into the
screen, pillars come rushing at him out of the distance, and the only thing you
control is which way he dodges, left or right. The score counts up for as long
as he stays on his feet, and the first pillar he runs into ends the run.

This is a port, not an original game. **Evasion** was written by **OBONO** for
the [Arduboy](https://www.arduboy.com) as an entry to the 5th Arduboy Game Jam,
and released under the MIT License. This repository carries it over to the
Flipper Zero: the Arduboy library is gone, and the game now talks to the Flipper
API directly, drawing into the firmware's canvas buffer, playing its tones on
the speaker and keeping its settings and high score on the SD card.

## The run

Each run opens with a second-long ready sign while the runner drops into place
at the bottom of the screen. Then the pillars start coming. Every pillar is
placed at a random spot across the field and moves straight at you; on its way
it grows from a sliver into a column as tall as the screen, and its shading
fills in from a light dither to solid as it closes in. Up to sixteen are in
play at once, with a field of drifting dots around them for a sense of speed.

A pillar that reaches you while you are in front of it ends the run: the runner
is thrown into the air, the screen shakes, and the game over screen shows your
score along with the high score, or **NEW RECORD!** when you have just beaten
it.

The score in the top left corner goes up by one every six frames you survive.
Steering scales with the speed of the pillars, so the faster they come, the
faster the runner moves sideways.

## Settings

| Setting | Values | Default | |
|---|---|---|---|
| Speed | 1 to 9 | 3 | How fast the pillars come at the start of a run |
| Acceleration | Off, Slow, Fast | Slow | Slow speeds the pillars up a notch every 450 frames, Fast every 225 |
| Density | 1 to 5 | 3 | How close together the pillars are |
| Thickness | 1 to 5 | 3 | How wide the pillars are |
| Simple mode | On, Off | Off | One-button play, see below |

The high score belongs to the settings it was made with. Leaving the settings
with speed, acceleration, density or thickness changed clears it. The bottom of
the settings screen shows the number of runs played and the total play time.

## Simple mode

Simple mode strips the game down to one button. The logo is skipped at launch,
the title has no menu, Back or OK starts a run, and after a crash the same keys
start the next one. There is no pause menu. Holding Down for a second on the
title or the game over screen brings up the options instead: Back then toggles
sound and OK opens the settings.

Switching simple mode on and leaving the settings brings up a notice that
explains this. Back keeps simple mode on; OK switches it off again and returns
to the settings.

## Controls

During a run:

| Key | Action |
|---|---|
| Left / Right | steer |
| Back | pause menu: continue, restart or back to the title |
| Back long | quit the game |

Restarting and going back to the title from the pause menu ask first. After a
crash, **OK** starts the next run and **Back** opens a menu to retry or go back
to the title.

In the menus, **Up** and **Down** move the cursor and **OK** selects. **Back**
toggles sound in every menu except the settings, where **Left** and **Right**
change the value under the cursor and **OK** steps it forward. The title menu
has **Game Start**, **Settings** and **Credit**; Back or OK leaves the credit
screen. A long press of Back quits the game from any screen. Sound starts on,
unless the Flipper is in stealth mode.

## How it works

The game logic is OBONO's original, kept close to the Arduboy code. A pillar is
three bytes, a sideways position, a depth and a width, and its place and size on
the screen come from a single perspective divide by its depth. The pillars live
in a ring of sixteen, a new one is added whenever the gap set by the density
setting has scrolled by, and one is dropped once it has passed you.

The port replaces everything under that logic, including the Arduboy2 library
5.2.1 the original was built on, with a small platform layer that keeps the
Arduboy API the game expects. The game draws into its own 1 KB framebuffer in
the Arduboy's page layout, and the draw callback copies it into the firmware's
canvas buffer in one pass, inverted so the picture keeps its light-on-dark look;
text goes through the game's own small font. Input arrives as Flipper key events
through a message queue and is folded into the Arduboy button bitmask, with OK
as the B button and Back as A: a short tap of Back is an A press, Back held
together with another key is A held, and Back held alone for 0.8 seconds quits.
The frame loop runs at 60 frames per second, the game's tones and tunes play on
the speaker, and the settings and records are kept in a 64-byte image of the
Arduboy EEPROM at `/ext/apps_data/evasion/evasion.save`, written when a run
ends and when you leave the settings.

## Building

The easiest way is [qUnleashed Desktop](https://github.com/DarkFlippers/qUnleashed)
and its Flibler tool (Tools > Flibler): point it at this repository, either the
Git URL or a local folder, pick the firmware channel, and it builds the `.fap`
on your computer when the SDK and toolchain are ready, or on the build server
otherwise, and can install it straight onto the connected Flipper.

The manual way is the firmware's build tool. Put the repository in
`applications_user/` of an Unleashed (or compatible) firmware tree and run:

```
./fbt fap_evasion
```

## License

This repository is released under the [MIT License](LICENSE), the licence the
original game was published under, as its credit screen says. The copyright
notice in it is OBONO's.

## Credits

**Evasion** (version 0.10, August 2020) is the work of **OBONO**, made for the
5th Arduboy Game Jam -
[community.arduboy.com/t/evasion-a-simple-action-game/9226](https://community.arduboy.com/t/evasion-a-simple-action-game/9226).

The Flipper Zero port is by ApertureFox Technology.

## Donation

| Service | Remark | QR Code | Link |
|---|---|---|---|
| <img src="https://cdn.simpleicons.org/boosty" alt="Boosty" width="14"/> **Boosty** | Support the project | <div align="center"><a href="https://boosty.to/apfxtech/donate"><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https%3A%2F%2Fboosty.to%2Fapfxtech%2Fdonate" alt="Boosty donation QR code" width="140"/></a></div> | [boosty.to/apfxtech/donate](https://boosty.to/apfxtech/donate) |
| <img src="https://raw.githubusercontent.com/gist/PonomareVlad/55c8708f11702b4df629ae61129a9895/raw/1657350724dab66f2ad68ea034c480a2df2a1dfd/YooMoney.svg" alt="YooMoney" width="14"/> **YooMoney** | RU payments only | <div align="center"><a href="https://yoomoney.ru/fundraise/1IV33POM6H4.260711"><img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https%3A%2F%2Fyoomoney.ru%2Ffundraise%2F1IV33POM6H4.260711" alt="YooMoney donation QR code" width="140"/></a></div> | [yoomoney.ru/fundraise/1IV33POM6H4.260711](https://yoomoney.ru/fundraise/1IV33POM6H4.260711) |
