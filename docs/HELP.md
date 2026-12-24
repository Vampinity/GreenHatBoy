# Help, and how to report a problem

[Back to the front page](../README.md) · [Install](../README.md#install) · [After a crash](PLAY.md#after-a-crash-or-a-freeze) · [What to expect](EXPECT.md)

**[Discussions](https://github.com/Vampinity/GreenHatBoy/discussions)** is the place for questions, your results and anything else.

**For a crash or a glitch**, open an [issue](https://github.com/Vampinity/GreenHatBoy/issues/new/choose) and pick a form: **Crash or glitch**, or **Send a run log**. The form asks for:

- Base PS5 or Pro, and your PS5 firmware (Settings > System > System Software > Console Information).
- Which build and which settings file you use. For the alpha: build T186, and `env.txt` from the zip (play settings v4.0). For the beta: Green Hat Boy, beta, and whether you changed `env.txt`.
- Where in the game it happened, and what you saw.
- For a crash: open the app once more first. Then copy the newest `crash-*.txt` from `/data/eglantineps5/logs/` and the `crash-*-eden_log.txt` with the same time next to it. No crash file? Attach `/data/eglantineps5/user/log/eden_log.txt`. The logs are on the PS5 itself, not on the USB drive: copy them to your computer with FTP or a file manager app on the PS5.

> [!NOTE]
> A log attached to an issue is public. Before you attach one, delete the two lines that contain `EDEN_PAD_OPEN` and `EDEN_PAD_USERS` (they hold your console's user number) and anything with your own folder names in it. Or let the tool do it: `python3 tools/pack-run.py <folder with the log> --out .` removes them and packs the run.

## If the setup stops

The first start builds the graphics before the game can start. When that's done, or can't go on, the screen tells you what to do.

| The screen says | What it means |
|---|---|
| "Pass complete. Close the game and start it again." | The setup is done. Press the PS button, close the app, open it and start the game again. |
| "Setup incomplete. Close the game and start it again." | It isn't done yet. Do the same, and it goes on with the rest. |
| "Make sure 3 GB is free on your PS5, then start the app again." | The setup needs room on the PS5's own storage, not on the USB drive. |
| "This beta needs game version 1.1.1 as a .nup file." | Your game is another version, or an .nsp file, an .xci file or a folder. |
| "This beta only runs this game with Vulkan. Choose Vulkan in Settings, Video, and start it again." | The alpha may have kept OpenGL. |
| "Close the app and start it again." | You started another game first. This one has to be the first after you open the app. |
| "Setup can't finish. Restart your PS5, then start the app again." | Do that. Still stuck? Open an issue with the words on the screen. |

In my tests of this build only the first two came up. The others are in the app, but I haven't tested them.

Never delete `/data/eglantineps5` to start over: your saves are in it.

## The log pool

Test runs up to 13 December are in [`runs/`](../runs/), one folder per run with the log, the settings and a short summary, and [`index.csv`](../index.csv) lists them, one row per run. If you test often and want to add your runs yourself, ask in Discussions; how to pack a run is in [`runs/README.md`](../runs/README.md).
