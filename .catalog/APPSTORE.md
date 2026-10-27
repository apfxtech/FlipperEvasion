# Evasion

A guy runs flat out into the screen while pillars come rushing at him out of the distance, and all you can do is steer him left or right. The score counts up for as long as he stays on his feet, with acceleration on the pillars keep getting faster, and the first one he runs into ends the run.

Evasion is a port of the Arduboy game by OBONO, made for the 5th Arduboy Game Jam. The port by ApertureFox Technology is native Flipper code: the Arduboy library is replaced by a small platform layer written against the Flipper API, which puts the game's own 1-bit framebuffer on the Flipper screen at 60 frames per second, plays its tones on the speaker and keeps the settings and the high score on the SD card.

## The run

Each run opens with a second-long ready sign while the runner drops into place. Then the pillars come: up to sixteen at a time, each at a random spot, drawn as a light dither while they are far away and filling in to solid as they close in. A pillar that reaches you while you are in front of it throws the runner into the air, the screen shakes, and the run is over.

Your sideways speed grows with the speed of the pillars, so the steering keeps up as the game speeds up. The score sits in the top left corner, and the best run is kept as the high score.

## Settings

- **Speed** - 1 to 9, how fast the pillars come at the start of a run. Default 3.
- **Acceleration** - Off, Slow or Fast. Slow speeds the pillars up a notch every 450 frames, Fast every 225. Default Slow.
- **Density** - 1 to 5, how close together the pillars are. Default 3.
- **Thickness** - 1 to 5, how wide they are. Default 3.
- **Simple mode** - On or Off, see below. Default Off.

The high score belongs to the settings it was made with: leave the settings with speed, acceleration, density or thickness changed and it is cleared. The settings screen also shows how many runs you have played and your total play time.

## Simple mode

Simple mode turns the game into one-button play. The logo is skipped at launch, the title has no menu, Back or OK starts a run and, after a crash, starts the next one, and there is no pause menu. Hold Down for a second on the title or the game over screen to bring up the options: Back then toggles sound and OK opens the settings. When you switch simple mode on and leave the settings, a notice explains this: Back keeps simple mode on, OK cancels it and returns to the settings.

## Controls

During a run:

- **Left / Right** - steer
- **Back** - pause menu: continue, restart or back to the title. Restarting and leaving ask first

After a crash:

- **OK** - run again
- **Back** - menu to retry or go back to the title

In the menus:

- **Up / Down** - move the cursor
- **OK** - select
- **Back** - toggle sound, in every menu except the settings
- **Left / Right** - change the value under the cursor in the settings; OK steps it forward too

A long press of **Back** quits the game from any screen. Sound starts on, unless the Flipper is in stealth mode.

## Credits

Original Arduboy game by **OBONO**, made for the 5th Arduboy Game Jam: [Evasion on the Arduboy community forum](https://community.arduboy.com/t/evasion-a-simple-action-game/9226). Flipper Zero port by **ApertureFox Technology**. Released under the MIT License.
