# While you play, after a crash, and going back

[Back to the front page](../README.md) · [Install](../README.md#install) · [What to expect](EXPECT.md) · [Help](HELP.md)

The readme in the zip says this too.

## For smoother play

- The setup before your first start builds the graphics for the places I played in my tests. In other places the first visit is the slowest, because the PS5 is still building them.
- In a new place, look around until the freezes get fewer.
- What was built is kept for next time. Quit with touchpad + L1 if you can, and save in the game first.

## While you play

- The first time in a new area: wait. The screen can stay black for a while. If it's still black after 5 minutes, it's stuck: close the app and start it again. This is about the game, not about the setup.
- Save in the game before you quit. To stop, press the touchpad and L1 together, then close the app.
- Before you leave the field: save in the game, stop as above, and open the app again. That gives the memory back. Loading a save inside the game doesn't. The game can crash or freeze while the next area loads, or soon after.
- Already have a save? Be careful with New Game. It overwrites the game's automatic save. The game asks first, so say no if you want to keep it.

## After a crash or a freeze

1. Is the picture stuck? Press the PS button and close EglantinePS5. If the PS5 itself doesn't react, or it switched off, restart it and run your jailbreak and ShadowMountPlus again.
2. Open EglantinePS5 again. After a crash it can say where it saved a report.
3. Start the game and choose Continue, or load your last save. What the PS5 had already prepared is kept, so the same place should load faster this time.
4. Does it crash again in the same place? Please tell us, with the steps under "Something wrong?". On this site that is the [Help page](HELP.md).

## Going back to an older version

I haven't tested whether a save made in this beta opens in an older version, or putting an exported save back. Make a copy anyway:

1. Save in the game and stop it. In Library, choose the game, press triangle, go to Save data and press square (Export a copy). It writes a folder called `save-export` next to roms. Then close the app.
2. If your game, keys, firmware or `save-export` are inside the `PPSA98515` folder, move them out first. Then delete that folder from the homebrew folder on the drive.
3. Put your old `PPSA98515` folder back, with its own `env.txt`. Didn't keep it? The alpha is on our release page, as alpha-t186.

Don't copy the old folder over the new one. That leaves files from both versions mixed together.

The alpha needs Handheld: in Library, set the game's Console mode to Handheld. If the alpha offers an update, choose Skip.

Its first start can be slow again.

Your save and the choices in the app's menus aren't in this folder, so these steps don't bring an older save back.

The alpha is still here: [alpha-t186](https://github.com/Vampinity/GreenHatBoy/releases/tag/alpha-t186).
