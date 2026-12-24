<div align="center">

# Green Hat Boy

**The Switch 2 version of Ocarina of Time,<br>in an emulator, on a jailbroken base PS5.**

Beta. Unofficial. The game isn't included: you need your own game, keys and firmware.

<img src="docs/img/ocarina-ps5-top.jpg" width="720" alt="The castle garden, full of flowers, with a guard in the gate, on a PS5">

<a href="https://github.com/Vampinity/GreenHatBoy/releases"><img src="docs/img/download.svg" width="320" alt="Download the beta"></a>

**[How it runs](#how-it-runs) · [Install](#install) · [Get help](docs/HELP.md)**

Made by **[Vampinity](https://github.com/Vampinity)** and **[GrowingBlackBeans](https://github.com/GrowingBlackBeans)**, with **[waveydude](https://github.com/waveydude)**

</div>

## How it runs

**You can play it, but it isn't perfect.** Some places are slow, it doesn't hold 30 fps, and it can crash.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/then-now-dark.svg">
  <img src="docs/img/then-now.svg" width="400" alt="Speed in the field, on a scale from 0 to 30 frames per second. The alpha of 15 November: about 19. The beta of 24 December: about 26.">
</picture>
</p>

| After the setup | |
|---|---|
| **The field** | about 26 fps |
| **Standing at the town gate** | about 19 to 22 fps |
| **The market** | about 19 to 20 fps |

I measured these in one test with this build, after the setup. The first 15 seconds in the field were slower, at about 22 fps. Under 20 fps the game itself slows down too.

<p align="center">
<img src="docs/img/ocarina-ps5-2.jpg" width="400" alt="The gate of the village, with a guard and two torches">
<img src="docs/img/ocarina-ps5-3.jpg" width="400" alt="The ranch: grass, a wooden fence and mountains behind it">
</p>

- **The first start is a setup of a few minutes.** Your PS5 builds the graphics for the places I played in my tests, before the game can start.
- **In other places the first visit is the slowest.** Your PS5 is still building the graphics there. They are kept for next time.
- **Black screen? Wait.** After the opening movies it took about 20 seconds in my test. In other places it can take longer. It looks like a crash, but give it time. If the screen is still black after 5 minutes, it's stuck: close the app and start it again. This is about the game, not about the setup.
- **Save often.** It can crash or freeze, for example when you leave the field. Before you leave it: save, press the touchpad and L1 together, close the app and start it again.
- **Already have a save? Be careful with New Game.** It overwrites the game's automatic save. The game asks first, so say no if you want to keep it.

It's only tested on one base PS5 on firmware 12.40, not on 13.x or 14.x. Starting a new game worked in both tests of this build, played by a script, up to the first steps out of the door. Walking around the first village isn't tested with this build. Most areas later in the game aren't tested at all. **[Everything to expect](docs/EXPECT.md)**

## The people who made this

Green Hat Boy was never one person's project.

### [GrowingBlackBeans](https://github.com/GrowingBlackBeans)

For most of the project, GrowingBlackBeans put in as much work as I did. This is his beta as much as mine. He did more than 1,000 test runs on his own PS5, built the log tools we used, and taught me how to test properly. He also made sure the graphics your PS5 builds are kept while you play, so a crash doesn't throw them away. Thank you for all of it.

### [waveydude](https://github.com/waveydude)

waveydude came in as a tester and was soon writing fixes himself, on two PS5s of his own. When memory runs out while the game is building a piece of graphics, it can now skip that piece and go on. Before, that ended the game. He also fixed one of the crashes when you leave the field. Thank you too.

### [Vampinity](https://github.com/Vampinity)

That's me. I started it and I make the builds. I'm not a developer, I work with Claude.

**[Read everything they did, and my full thank-you](CREDITS.md#thank-you)**

## Install

**You need:**

- A **jailbroken base PS5** with **ShadowMountPlus** 1.7beta4 or newer, and at least 3 GB of space left on the PS5 itself
- A **USB drive** formatted as exFAT, with room for your game (about 25 GB). No USB drive? Use FTP, below
- **Your own game**, version 1.1.1, as one .nup file, and your own `prod.keys` and firmware files (.nca), from your own console. That's not the firmware of your PS5

I don't explain jailbreaking or how to get those files. I only tested version 1.1.1 as a .nup file. The app is made to refuse anything else, also an .nsp or .xci file, but I haven't tried one.

**Is your PS5 on firmware 13.x or 14.x, or is there already an EglantinePS5 on it?** First open "Firmware 13.x and 14.x" or "Coming from the alpha" further down.

1. On a USB drive (exFAT), make a folder called `eglantine` with three folders in it: `keys`, `firmware` and `roms`. Put `prod.keys` in `keys`, the unpacked firmware files (.nca) in `firmware` and your game in `roms`.
2. Unzip the download. Put the `PPSA98515` folder from it into the `homebrew` folder on the same drive (make it if it isn't there). Eject the drive.

   <img src="docs/img/steps/usb-drive.svg" width="480" alt="The USB drive: in homebrew the PPSA98515 folder, in eglantine the folders keys, firmware and roms">

3. Plug it into the PS5, run your jailbreak and ShadowMountPlus, and open EglantinePS5.
4. Go to Settings, then Game files. Choose Parent folder until it's gone, then open `mnt` and the `usb` folder that has `eglantine` in it. That's `usb0`, `usb1` or another number, depending on the port. Open `eglantine` and press triangle to use this folder. Close the app completely and open it again.

   <img src="docs/img/steps/choose-folder.svg" width="480" alt="Settings, Game files, Parent folder until it's gone, then mnt, usb0 or another number, eglantine and triangle. Then close the app and open it again">

5. **The setup, only the first time.** Choose your game in Library and press X. The app now builds 3,245 graphics, and the game doesn't start yet. That took about 3 to 4 minutes on my PS5, and it can take longer on yours. Don't close it before the screen says **"Pass complete. Close the game and start it again."** in small red letters on a black screen. Then press the PS button, close the app, open it and start your game again. Does it say something else? Look under "If something is different".

   <img src="docs/img/steps/setup-done.svg" width="480" alt="Drawing of the TV when the setup is done. It says: Pass complete. Close the game and start it again.">


After that the game starts without the setup. In a new game the screen stayed black for about 20 seconds after the opening movies in my test, so just wait.

Don't use rest mode during the setup, I haven't tested that. If it stops halfway, start the game again and it goes on with the rest.

**Never delete the folder `/data/eglantineps5` on the PS5: your saves are in it.**

### With FTP, without a USB drive

I haven't tested this beta with the game itself on the PS5's own storage. You need about 28 GB there: 25 for the game and 3 extra.

1. Copy the `PPSA98515` folder to `/data/homebrew` on the PS5.
2. Put your own files in `/data/eglantineps5`, in the folders `keys`, `firmware` and `roms`. Make them if they aren't there. Need the space back later? Delete only the game in `roms`, not the whole folder.
3. Restart the PS5, run your jailbreak and ShadowMountPlus, and open the app. There's no folder to choose. Go on with step 5 above.

### If something is different

<details>
<summary><b>No tile, "Setup required" or another message</b></summary>

<br>

- **Is there a `homebrew` folder on the drive already?** Put only `PPSA98515` in it. Never drag a whole `homebrew` folder onto a drive that has one: on a Mac that can delete the other apps in it.
- **No tile called EglantinePS5?** Restart the PS5, run your jailbreak and ShadowMountPlus again, and wait a moment.
- **Can't find the drive in step 4?** The list starts on the PS5 itself. Go to the top line, Parent folder, and press X. The cursor jumps away each time, so go back to the top line until that line is gone.
- **"Setup required"?** That's not the setup of step 5. A file is missing or in the wrong folder. The message says which.
- **Any other message?** [What each message means](docs/HELP.md#if-the-setup-stops)

</details>

<details>
<summary><b>Firmware 13.x and 14.x</b></summary>

<br>

Before you copy the app: delete `env.txt` in the unzipped `PPSA98515` folder, copy `env-13x.txt` from the zip into that folder and rename it to `env.txt`. With the normal file, earlier builds ran out of memory and crashed on 13.x.

On 14.x I'd try the same file, but I can't promise it works. You also need a jailbreak and ShadowMountPlus that work on your firmware.

This build isn't tested on 13.x or 14.x. If you try it, please let us know how it goes.

</details>

<details>
<summary><b>Coming from the alpha or another EglantinePS5</b></summary>

<br>

This beta uses the same app number (PPSA98515) as the EglantinePS5 you have, so keep only one of the two.

First copy your save, in the old app: in Library, choose the game, press triangle, go to Save data and press square (Export a copy).

It writes a folder called `save-export` next to roms. Close the app and copy that folder to your computer. I haven't tested putting it back.

1. Is your game, keys, firmware or `save-export` inside the old `PPSA98515` folder? Move them out first. Then copy the old folder to your computer, as a backup. Don't keep a second copy on the drive.
2. Delete it from the drive, then drag the new `PPSA98515` folder into homebrew. Do not copy the new one over the old one. Did you once copy the app to the PS5's own storage (`/data/homebrew`)? Then delete it there, put the new one in the same place, restart the PS5 and run your jailbreak and ShadowMountPlus again. Two copies get in each other's way.
3. Use the new `env.txt`, not your old one (on firmware 13.x or 14.x: the one made from `env-13x.txt`). If you added lines of your own to the old one, add only those. With an old `env.txt` there should be no setup: the game then starts and stutters like before, and the app doesn't tell you. I haven't tested that.
4. Run your jailbreak and ShadowMountPlus, open the new app and go to Settings, then Video. Renderer should say Vulkan: this beta is made to start the game only with that. Resolution should say "1x (native)" and Frame generation should be off. That is how the app starts, but the alpha may have kept other choices. Then go on with step 5 of the install. If the app can't find your game, do steps 1 and 4 first.

Your saves and the choices in the app's own menus are kept on the PS5, not in this folder.

Your first start with this version is the setup, also if you had the alpha. I haven't tested going from the alpha to this build.

**Never delete `/data/eglantineps5` on the PS5: your saves are in it.** The beta goes on with the same save, and I haven't tested whether that save still opens in the old version afterwards.

**Is the beta running?** In Library, choose the game, press triangle and open Video. Only the beta has a row called Picture size there. Don't go by the version numbers: the app's own menu says v1.219.028, the same number as in the alpha, and the PS5 says 01.999.029. Both are right for this beta. This beta doesn't update itself.

</details>

<details>
<summary><b>The sharper 1440p picture</b></summary>

<br>

This beta draws at 1080p, in the game's handheld mode. For 1440p: in Library, choose the game, press triangle, open Video and set Picture size to "Sharp (1440p)". You see it the next time you start the game. "Handheld" is the 1080p one.

It ran about 1 fps slower in earlier tests. I haven't tested it with this build.

</details>

<details>
<summary><b>What's in the zip</b></summary>

<br>

- `PPSA98515`: the app. The play settings are in `env.txt` inside it.
- `shader_set`, a folder inside `PPSA98515`: our own list of the graphics the setup builds. Leave it there. The graphics themselves are made on your PS5, from your own game.
- `env-13x.txt`: the settings for firmware 13.x, and the ones to try on 14.x. See "Firmware 13.x and 14.x" above.
- LICENSE: GPL-3.0-or-later.
- NOTICES.txt and THIRD_PARTY_NOTICES.md: the other projects in this build and their licences.

</details>

**[While you play, after a crash, and going back](docs/PLAY.md)**

I installed an earlier build of this beta from a USB drive like this, with the folders of step 1 already on it. Nobody has done it with this exact zip yet. If a step is wrong or unclear, [please tell us](https://github.com/Vampinity/GreenHatBoy/issues/new/choose).

## Where it goes from here

I'm stepping away for now. I just want to enjoy the game from here.

The source of this beta is open. Any project can use what we made. Please do.

If Ocarina on PS5 gets better from here, it will probably happen in **[PS5NS2](https://github.com/GrowingBlackBeans/PS5NS2)**, GrowingBlackBeans' own Switch 2 emulator project for the base PS5, which carries on from this work.

Also have a look at **[Mariachii](https://github.com/mihawk-99/PS5_Mariachii)**, Mihawk's own Switch 2 emulator for PS5.

## More

- **Something wrong?** [How to report it](docs/HELP.md)
- **Questions or results?** [Discussions](https://github.com/Vampinity/GreenHatBoy/discussions)
- **Source code of this build:** on [the release page](https://github.com/Vampinity/GreenHatBoy/releases)
- **The alpha of November:** [its tests and install steps](docs/ALPHA.md)
- **Everyone whose work is in here:** [CREDITS.md](CREDITS.md)

<details>
<summary><b>Built on, licence and small print</b></summary>

<br>

Built on [viejunerd's EglantinePS5 NUP build](https://github.com/viejunerd/Eglantine-PS5-), [heydemoura's EglantinePS5](https://github.com/heydemoura/EglantinePS5) and the [Eglantine](https://github.com/Djihads80/Eglantine) emulator core, with work from the Eglantine and Eden teams, [Frizti](https://github.com/Frizti) (Fritchii), Dark (the Dynamic FPS patch), [zortos293](https://github.com/zortos293), DuskDarf1 and the Lichii contributors, [Duck912](https://github.com/Duck912), [mihawk-99](https://github.com/mihawk-99), exploitizm, notquiteog and many others. Most of the new code is written with Claude, some first drafts with ChatGPT.

GPL-3.0-or-later. See [LICENSE](LICENSE). The source of each build is published with it.

**Unofficial and experimental. No game, keys or firmware are included or linked here.** You need your own legally obtained copy of the game. Shader caches and saves are made on your own console and are never shared here. The app holds our own list of which graphics to build, not the graphics themselves. "Green Hat Boy" is this project's own name; it is not from or endorsed by the game's maker. Expect crashes and save often. Not affiliated with or endorsed by Nintendo, Sony, the Eglantine team or the Eden team; please send problems with these builds here, not to them. It is not for sale.

Nintendo Switch 2 and The Legend of Zelda: Ocarina of Time are trademarks of Nintendo. PlayStation and PS5 are trademarks of Sony Interactive Entertainment. They are named here only to say what this project runs and what it runs on.

</details>
