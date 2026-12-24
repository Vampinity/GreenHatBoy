# What to expect from the beta

[Back to the front page](../README.md) · [Install](../README.md#install) · [While you play](PLAY.md) · [Help](HELP.md)

You can play it, but it isn't perfect. Some places are slow, it doesn't hold 30 fps, and it can crash. Most areas later in the game aren't tested.

## Speed and waiting

**The first start is a setup.** The app builds graphics before the game can start. That took about 3 to 4 minutes on my PS5. I haven't measured other consoles.

| Place | After the setup |
|---|---|
| **The field** | about 26 fps |
| **Standing at the town gate** | about 19 to 22 fps |
| **The busy market in town** | about 19 to 20 fps |
| **Black screen before the field** | about 25 seconds |
| **Black screen before the town** | about 17 seconds |

- I measured this table in one test with this build, after the setup. Earlier builds had freezes of up to about 1.5 seconds in the market.
- **The first visit:** the field ran at about 22 fps for the first 15 seconds and then at about 26.
- The setup covers the places I played in my tests: the opening, the first house and village, the field and part of the town. The first time you go somewhere else is the worst, because the PS5 is still building the graphics there. A long black screen looks like a crash, but give it time.
- Under 20 fps the game itself also runs slower, like slow motion.
- The market numbers come from one walk.
- It draws at 1080p, in the game's handheld mode. How to switch to 1440p is under [Install](../README.md#install). I haven't tested 1440p with this build.

[Tips for smoother play](PLAY.md#for-smoother-play)

## Known problems

- **Crashes and freezes.** My longest test ran for 65 minutes without a crash, on an earlier build, but only back and forth between the field and the town gate. The game can crash or freeze when you leave the field for the next area.
- **Dark ground.** After a load the ground can stay dark for about 3 seconds, and the picture can show patches.
- **I haven't run my whole release check on this build.** Those are the tests I do before I put something out, and an earlier build failed them three times. I put it out anyway because I'd like to hear what you run into.

## What is tested, and what isn't

| Tested | Not tested |
|---|---|
| One base PS5 on firmware 12.40 | The PS5 Pro and other firmware like 13.x and 14.x, also the settings file for 13.x |
| The field, the town gate and the market (one walk on this build, much more on earlier ones). A new game, up to the first steps out of the door (two tests of this build, played by a script) | Walking around the first village with this build, and most places beyond these |
| Game version 1.1.1, as a .nup file | Other versions and file types. The app is made to refuse them |
| The setup from start to end (once), going on with a setup that stopped halfway (once), and starting the game after it (three times) | Rest mode during the setup |
| | A long session with this build |
| | Going from the alpha to this build |
| | 1440p with this build |
| | Installing this exact zip from a USB drive by hand |
| | Building the app from the source on another computer |

**A new game:** we started one hundreds of times in November, so the opening, the first house and the village are places we know well. A new game worked in both tests of this build, played by a script: the opening, the house and out of the door, without a crash. After the opening movies the screen stayed black for about 20 seconds. The opening still stopped a few times for a moment, the longest I counted was 1.4 seconds.

## Why it's built on an older emulator

This beta is built on the version of the emulator we started with, from early November. With three of us working at the same time, we agreed on one common build, so we could compare our results. Newer versions have speed work that isn't in here. This shows how far our build got, not how far Eglantine can go.
