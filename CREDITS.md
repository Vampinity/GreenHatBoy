# Who did what

The full list behind the short version on the [front page](README.md). It is long on purpose: this project stands on a lot of other people's work, and each of them should be able to find their part here.

## Thank you

GrowingBlackBeans joined on day three, and for most of the project he put in as much work as I did. This is his beta as much as mine. He did more than 1,000 test runs on his own PS5, built the log tools we used, and taught me how to test properly: change one thing at a time, and always compare it with a start where nothing changed. He also made sure the graphics your PS5 builds are kept while you play, so a crash doesn't throw them away and the game gets smoother the more you play. Thank you for all of it.

waveydude came in a few days later as a tester and was soon writing fixes himself, on two PS5s of his own. When memory runs out while the game is building a piece of graphics, it can now skip that piece and go on. Before, that ended the game. He also fixed one of the crashes when you leave the field. Thank you too.

Vampinity

## Made together

Green Hat Boy was never one person's project. I'm Vampinity: I started it and I make the builds. Two people built it with me, and a good part of what keeps the game running comes from them.

### [GrowingBlackBeans](https://github.com/GrowingBlackBeans)

For most of the project, GrowingBlackBeans put in as much work as I did. He worked on Green Hat Boy from 7 November to 16 December, and on 39 of those 40 days there is a test run or a commit of his in this repository.

| | |
|---:|---|
| **1,089** | test runs with logs, all on firmware 13.60, which I can't test myself |
| **about 725** | of those counted in 29 test batches, to find out what the settings really do |
| **66** | merged pull requests and 197 commits of his own |
| **31** | pull requests of waveydude's and mine that he reviewed |
| **135** | written notes, and the first version of all three shared rule books |

- **What the game has built is kept.** His patch saves the list of built graphics every 20 seconds while you play. After a crash or a quit it is still there, so the next start stutters less.
- **The very first start got past the black screen.** With his patch and one other setting, 3 of 3 very first starts got past it on my console on 12 November. Without them it was 0 of 3.
- **A hitch after the long loading screen, nearly gone.** He found it, I built the fix and he proved it. Without the fix there was a hitch of about 0.2 seconds in 173 of 173 five-second stretches. With it there was one in 5 of 350.
- **He gave a verdict on 90 settings.** He took most of them out, alone or in groups, and counted what changed. Without the settings that choose which processor core does what, walking the field was about 1.3 fps slower. Without another one, the loading screen took about 10 seconds longer. 88 of the 90 are in this beta, at the value he tested.
- **Firmware 13.x.** The settings file for 13.x in the zip uses his value. On his console the alpha missed the house door in 3 of 3 starts with the normal value, and in 1 of 10 with his.

He also wrote `eglog`, which turns the log of a run into a report you can read, and he made our testing stricter: say what counts as better before you start, and publish the failures too.

His own test numbers come from his base PS5, on the alpha or on his own builds. This beta itself has only run on my console.

### [waveydude](https://github.com/waveydude)

waveydude started as a tester in November and was soon writing fixes himself, most of them for memory and crashes. He played much further into the game than our test routes go, and his long sessions found crashes ours never reached. One of them ran for 2.3 hours from a new game without a crash, on his own build, with about 38 minutes of it paused.

| | |
|---:|---|
| **2** | base PS5s he tested on, firmware 13.60 and 9.40 |
| **72** | runs with logs: 43 in this repository and 29 in two open pull requests |
| **84** | commits in his own public build, and 11 here |
| **11** | written reviews of our work |

- **He fixed one of the crashes when you leave the field.** In our tests on the alpha, crashes at big area loads went from 3 of 4 starts to 0 of 3.
- **The game waits instead of quitting.** In three places where a refused memory request used to end the game, the app now waits and tries again. Graphics that can't be built are skipped. You may see a pause where the game used to close.
- **Two big memory requests, cut into small pieces.** Each one had ended a session of his.
- **He found a needless wait in the drawing and published a fix for it** on 22 November, before we did. The beta has our later version of that change.
- **The scorer the three of us share is his.** GrowingBlackBeans built the rest of the scoring tools around it.

His numbers also come from his own consoles and from earlier builds, except where it says our tests. He keeps his own build for firmware 13.60: [waveydude/Eglantine-PS5-](https://github.com/waveydude/Eglantine-PS5-).

Everything both of them did, with dates and links: [further down this page](#in-detail).

## In detail

Everything below is the long version, person by person.

## [Vampinity](https://github.com/Vampinity) · started and runs the project

Builds every version, tests it on a real base PS5 (the standard model, not the Pro) and writes the fixes that come out of that. From 5 to 16 November, in numbers (counted early on 16 November):

| | |
|---:|---|
| **146 hours** | of PS5 time in automated test batches |
| **1,606** | test runs, in 458 batches |
| **123 hours** | of recorded picture checked frame by frame, about 26 million frames |
| **174** | test builds |
| **643** | patches in T186, the alpha build: own work and ports of other people's work |
| **735** | switches, own and ported, each tracked in a ledger with the runs that used it |

What came out of it:

- **A test bench that runs by itself on a real PS5.** It sets up each run, starts the game, plays a scripted walk, records the picture and checks every frame for flashes and stutter. That is where the numbers above come from.
- **The log pool in [`runs/`](runs/).** The packer that takes private details out of a run before it goes up, and the index of all runs, are his. The folder layout was GrowingBlackBeans' idea.
- **Found what causes the flashes in the fast settings.** The game's own worker threads rewrite graphics memory while the previous frame is still being drawn. A test version that made them wait showed no flashes at all. The guard built on that finding removes the large bright flashes and the jumping icons, at about 3% speed standing in the village; short dark flickers still show in most runs. It sits on top of GrowingBlackBeans' frame race fix.
- **Freezes cut from over 4 seconds to about 1** in places the console has seen before. On the PS5 the freeze turned out to be shader translation, not the graphics driver. (Shaders are the small drawing programs the game uses, and the emulator has to translate each one for the PS5.) So the app now translates them before play. The idea comes from Fritchii and zmckenney; the PS5 version is new. On by default.
- **No dark full-screen flashes in the default settings.** A meter that counts flashes in the recorded picture traced them to timing, and proved Duck912's frame wait on the PS5: 0 flashes in 8 of 8 runs at the pond. This is about dark flashes only.
- **About 1.3 fps from choosing which processor cores do what**: 13.9 to 14.3 fps became 15.0 to 15.7 on the walk from Link's house (base PS5, 12.40, docked). GrowingBlackBeans measured about the same on his console: 19.0 fps with it and 17.7 without, walking the field ([#55](https://github.com/Vampinity/GreenHatBoy/pull/55)).
- **The whole game's shaders converted in about 4 minutes where it took 67**, and in 860 MB where it took 4.3 GB. Opt-in and not for play yet; built on Fritchii's whole-game recipe.
- **Measured what holds open areas back, and where memory runs out** (11 November, first measurements). In heavy views the limit is the emulator's own work for each object, not the PS5's graphics chip. Around an area change the free memory drops to a few MiB (megabytes), and in a wide open area the pause menu makes the emulator throw away and rebuild about a thousand images.
- **Found why a fresh install crashed or froze on its very first start** (12 November). With nothing prepared yet, the first scene after the opening movie keeps the graphics side busy for about 25 seconds. The game does not wait that long, runs ahead and overwrites commands that were still waiting to be drawn. With two settings, 3 of 3 first starts got past that point in the test of 12 November, against 0 of 3 without. The two settings, one of them GrowingBlackBeans' trust copy, are on in the beta.
- **Made the title movie play smoothly** (12 November). Two settings took the movie frames that were thrown away from over 650 to under 90 over the whole movie, in both test starts. They are in the alpha's play settings v4.0.

## [GrowingBlackBeans](https://github.com/GrowingBlackBeans) · built this with us from 7 November to 16 December

The project's second developer. Vampinity says it plainly: for most of the project GrowingBlackBeans put in as much work as he did himself.

He tested the builds on his own base PS5, traced several of the worst bugs, wrote fixes that are in every build since, and then spent more than three weeks finding out what the settings really do. From 11 November his runs, patches, tools and notes are in this repository, in his own folders. In numbers (counted 23 December):

| | |
|---:|---|
| **39 of 40** | days with a test run or a commit of his, 7 November to 16 December |
| **1,089** | test runs with logs in [`runs/GrowingBlackBeans/`](runs/GrowingBlackBeans/), all on firmware 13.60. The logs cover about 149 hours of console time, most of it automatic tests |
| **29** | test batches, for the question "what does every setting do?". About 725 of the runs above are counted starts in them |
| **66** | merged pull requests and 197 commits of his own |
| **25** | patches in his own series ([`patches/GrowingBlackBeans/`](patches/GrowingBlackBeans/)): 24 his, one a port of a Lichii fix |
| **31** | pull requests of the others that he reviewed, in 35 reviews |
| **135** | written notes in [`docs/GrowingBlackBeans/`](docs/GrowingBlackBeans/) |

Read every number below with this in mind: his tests ran on his own console, on the alpha or on his own builds. None of these numbers was measured on the beta. "In the beta" means the fix or the setting is in that build.

### Fixes you play with

- **What the game has built is kept** (`EDEN_GBB_PIPELINE_SAVE_20S`, on for everyone since 9 November). The list of graphics a session has built is saved every 20 seconds, so it survives a crash or a quit. It is why a start after a crash is smoother. On his route the game rebuilt about 390 graphics during play without it, and 76 with it.
- **An early freeze while playing.** He found it and fixed it by 8 November. His fix is in every build since and needs no switch.
- **Trust copy** (`EDEN_GBB_TRUST_COPY`, 9 November). The emulator read a list of drawing commands from memory a second time and got the next frame's commands. He wrote the fix against the crashes that caused when the game runs one frame ahead. The beta does not run a frame ahead, but his fix turned out to matter somewhere else: with it and one other setting, 3 of 3 very first starts got past the black screen on Vampinity's console on 12 November, against 0 of 3 without. On starts from a save it changed nothing he could measure, by his own later test ([#80](https://github.com/Vampinity/GreenHatBoy/pull/80)). With the beta, one new game was started, up to the first steps out of the door, and it didn't crash.
- **A hitch after the long loading screen** (`EDEN_MEMORY_REPORT_THREAD`). He found by 7 November that the memory report held up the thread that draws the picture. Vampinity built the fix and he proved it on 5 December: a hitch of more than 0.15 seconds, usually about 0.2, in 173 of 173 five-second windows without it, and in 5 of 350 with it ([#88](https://github.com/Vampinity/GreenHatBoy/pull/88)).
- **The long hitches from one big texture.** He found the cause on 8 and 9 November: one large texture was decoded again and again, every 20 to 25 seconds. The setting that fixes it is not his. With it the worst frame on Vampinity's console went from 243 to 448 ms down to 110 to 173 ms. That test used the value 300; the beta uses 120.
- **A freeze in the intro with "Write logs immediately" on.** His find of 7 November, fixed in the driver by Vampinity.
- **The settings file for firmware 13.x** (`env-13x.txt`, 16 and 17 November). The smaller memory value in it comes from him and his tests. On his console the alpha missed the house door in 3 of 3 starts with the normal value, against 1 of 10 with his.
- **Smaller things that are in the beta too:** two memory marks with his values (no stall at the house door in one test start, against 1 to 3 seconds without, so a weak result), a fix for the order of graphics snapshots, and the frame rate line every 5 seconds that many of the speed numbers in the logs are read from.
- **Traced the crash at the water in the first village and the flashes of one frame ahead.** That pointed the way to the copy guard. He also brought in two fixes against bright flashes, written by notquiteog (Dragoon) and NX2navi. They were tested with one frame ahead, which the beta does not use.

### "What does every setting do?"

His biggest piece of work, from 22 November to 15 December. Take settings out, one alone or a group together, start the game many times, see what changes. The rules for each batch were written down before it started, so nobody could talk a result up afterwards.

- **29 test batches, about 725 counted starts, 27 of 27 planned points closed.** A few of those were passed on to later work. His own count, in his [close-out of 15 December](docs/GrowingBlackBeans/phase4-close-2026-12-15.md), reviewed by Vampinity ([#119](https://github.com/Vampinity/GreenHatBoy/pull/119)).
- **88 of the 90 settings he wrote a verdict for are in the beta, at the value he tested.** The other two belong to a fix of waveydude's that is not in this build. For most of the 90 the verdict is "no change seen", which is worth knowing too, and a few were settled from the logs or the code without a start of their own.
- **He did not write these settings. He showed that they matter.** Without each of these, on his console with the alpha:
  - which processor core does what: about 1.3 fps slower walking the field, 17.7 against 19.0 ([#55](https://github.com/Vampinity/GreenHatBoy/pull/55)). Our own list still had this one as "unknown" on 19 November.
  - the direct page table, together with the page reuse that hangs on it: about 1 fps slower walking the field ([#57](https://github.com/Vampinity/GreenHatBoy/pull/57))
  - lazy present: about 10 seconds more loading screen ([#104](https://github.com/Vampinity/GreenHatBoy/pull/104))
  - two graphics builders: freezes after the loading screen of 2.1 to 10.2 seconds, against 1.2 to 3.5 with them ([#108](https://github.com/Vampinity/GreenHatBoy/pull/108))
  - three memory settings: roughly 180 to 200 MiB less free memory in one piece at the loading screen, each. A fourth, the limit on the file cache, showed the same once, in a group, and he calls it not settled ([#47](https://github.com/Vampinity/GreenHatBoy/pull/47), [#52](https://github.com/Vampinity/GreenHatBoy/pull/52), [#54](https://github.com/Vampinity/GreenHatBoy/pull/54), [#55](https://github.com/Vampinity/GreenHatBoy/pull/55))
- **Park wait.** The idea and the code are DuskDarf1's (Lichii), ported by Vampinity. He tested it on 13 December: 22.6 against 19.3 fps walking the field, 4 starts with it against 16 without ([#111](https://github.com/Vampinity/GreenHatBoy/pull/111)). He called it a candidate and asked for a picture check and a docked test first.

### Tests

- **Firmware 13.60, which we cannot test ourselves.** All 1,089 runs are from his base PS5 on 13.60. 211 are from before 16 November, the early ones mostly played by hand on one fixed route, from the house into the village and a loop to the water. 878 came after, nearly all scripted.
- **The first long new game on record:** 48 minutes from the very start without a crash, on 12 November with his own build, on a console that had already built much of the graphics. It showed that the stutter of a first visit bothers a new player more than the average speed does.
- **Long sessions by hand on the alpha,** 102 minutes on 20 November and 61 minutes on 3 December, to see how memory wears down ([#31](https://github.com/Vampinity/GreenHatBoy/pull/31), [#60](https://github.com/Vampinity/GreenHatBoy/pull/60)).
- **Test builds of his own:** 27 by 14 November, by his own count, and more after. They were for people who already knew the setup.
- **He checked waveydude's refusal fit** on 15 December: 0 refused memory requests in 8 starts with it, against 5 to 21 in each start without ([#118](https://github.com/Vampinity/GreenHatBoy/pull/118)).

### Tools and methods

- **The log toolkit `eglog`** ([`tools/GrowingBlackBeans/eglog/`](tools/GrowingBlackBeans/eglog/), from 11 November): 21 programs plus their tests. It turns a run's log into a one-page report and tells whether a difference between two settings is bigger than the normal spread between identical runs.
- **The shared scoring** ([`tools/stk/`](tools/stk/), from 16 November). The scorer itself is waveydude's. The common rules, the reader for everyone's folders, the gate and the check that a run used the right build are his.
- **Scripted routes** for the first village and a later area, and a more reliable house door: from 3 misses in 12 starts to 5 of 5 ([notes on the door](tools/GrowingBlackBeans/steer/baseline-door/README.md), [#18](https://github.com/Vampinity/GreenHatBoy/pull/18)). Built on Vampinity's script runner.
- **The evaluation pipeline** (4 and 5 December, [#67](https://github.com/Vampinity/GreenHatBoy/pull/67)): it reads every run again with the same tools. A second read stays sealed until the two are compared, so one can't colour the other.
- **Measuring switches** in his patch series: a breakdown of the graphics thread's time, a per-second summary and a timeline of each frame, and a recorder for the two seconds before a slow frame. Most of the 25 patches are measuring tools like these, off unless switched on. He also tried **two frames in flight**: +2.0 fps walking in his night session, with flicker ([night review](docs/GrowingBlackBeans/review-2026-11-12-night.md)).
- **Failures published as failures.** Three tries to make read sync cheaper did not work, and he wrote that up too ([notes](docs/GrowingBlackBeans/read-sync-is-a-fence-wait-2026-11-13.md)). It saved the rest of us the work.
- **The folder layout of the log pool** was his idea.

### Reviews and documents

- **Three shared rule books, all put here by him on 16 November:** [MEASURING.md](docs/MEASURING.md) (how we measure, agreed by all three of us), [RUN-CONTRACT.md](docs/RUN-CONTRACT.md) (what a run must say about itself, shaped with waveydude) and [WORKFLOW.md](docs/WORKFLOW.md) (his proposal for how to work).
- **31 pull requests of the others reviewed** (29 of Vampinity's, 2 of waveydude's), 17 November to 11 December. His reviews caught real mistakes: a helper that could say "all put back" while the stored caches were still set aside ([#61](https://github.com/Vampinity/GreenHatBoy/pull/61)), and runs that were not on the agreed base build and didn't say so ([#99](https://github.com/Vampinity/GreenHatBoy/pull/99)).
- **What a base PS5 can and cannot do with this game** ([`technical-limits.md`](docs/GrowingBlackBeans/technical-limits.md)), and a second look at both sets of runs from the logs ([second opinion](docs/GrowingBlackBeans/review-2026-11-11-second-opinion.md)).
- **The memory readings of 1,055 runs** (968 of them Vampinity's). With Vampinity's squeeze tests that put the spare memory in the first village at about 0.8 to 1 GB, lowest at the door into the village ([`memory-wall.md`](docs/GrowingBlackBeans/memory-wall.md)).
- **He started 8 of the 10 public [discussions](https://github.com/Vampinity/GreenHatBoy/discussions),** among them the milestones and the one way of working.
- **He corrected himself in public,** for example a setting he first called harmless and then showed to matter ([#80](https://github.com/Vampinity/GreenHatBoy/pull/80)).

## [waveydude](https://github.com/waveydude) · collaborator

He started as a tester in November and was soon writing fixes for the build, most of them for memory and crashes. He tests on two base PS5s and plays much further into the game than our test routes go, so his sessions found crashes that ours never reached. He also keeps his own Ocarina build of EglantinePS5 for firmware 13.60, with his memory fixes and settings: [waveydude/Eglantine-PS5-](https://github.com/waveydude/Eglantine-PS5-). In numbers (counted 23 December, from GitHub only, so a minimum):

| | |
|---:|---|
| **2** | base PS5s he tests on, firmware 13.60 and 9.40 |
| **72** | runs with logs: 43 in [`runs/waveydude/`](runs/waveydude/) and 29 in two open pull requests |
| **84** | commits in his public build, and 11 in this repository |
| **8** | pull requests here: 4 merged, 2 approved and still open, 2 closed by him |
| **11** | written reviews of the others' work |
| **12 + 18** | messages with fixes, logs and numbers on the old project thread, and posts in the discussions here |

Read the numbers below with this in mind: his tests ran on his own consoles, on the alpha or on his own builds. The tests marked as ours ran on Vampinity's console, also before the beta. None of these numbers was measured on the beta. "On in the beta" means the fix is in that build and switched on. Most of these fixes are for rare moments late in a long session, so our short tests could rarely show an effect. Where a line gives no result, there is no separate test. Two were tested alone and made no difference we could measure: builds taking turns, and writing the driver's file less often.

### Fixes you play with

- **One of the crashes when you leave the field** (`EDEN_UP_W_HEAP_RESERVE_FIX`, on in the beta). The emulator keeps spare memory for big loads. Giving one piece back could take the memory of the piece next to it away too, and the next use crashed. His fix gives each piece its own memory. In our tests on the alpha, crashes at big area loads went from 3 of 4 starts to 0 of 3. It is one of the crashes there, not all of them. In 16 later starts this case never came up, so those could not show anything.
- **The game waits for memory instead of quitting** (on in the beta). In three places where one refused request used to end the session, the app now waits for memory to come free, and the waits share one deadline ([his commit of 11 November](https://github.com/waveydude/Eglantine-PS5-/commit/bef232bb72fba49af9416b4937a971b5d8fa6542), after mihawk-99's work). You may see a pause where there could have been a crash. How many crashes it prevents is not known.
- **Two big memory requests, cut into small pieces** (on in the beta). Each had ended one of his sessions. A texture check now works in 16 KiB pieces instead of one request as big as the texture, 32 MiB in his crash. The JIT's jump table (the JIT turns Switch code into PS5 code) is split into 128 small tables instead of one that needed 62 MiB in one go ([commit](https://github.com/waveydude/Eglantine-PS5-/commit/a657c6b764f15203a966f9249def754129feef81)). He got past both spots in one run each.
- **Six memory commits, in every build since T113 of 10 November.** The graphics driver asks the app for memory and tries again before it gives up. A graphics program that can't be built for lack of memory is skipped instead of ending the game. A guard stops a broken count from asking for about 80 GiB. Medium blocks are tried again in a smaller form, the driver's compiler tries a smaller block, and a worker frees its memory before it says it is done (his port of a Lichii fix). Something may be missing on screen for a moment where the game used to close.
- **Graphics builds take turns when memory is short, and get a second try** (on in the beta, his commits of 10 November).
- **A texture stays when there is no room to put it away** (on in the beta, [commit](https://github.com/waveydude/Eglantine-PS5-/commit/711c2c709)). It comes from a crash of his on 11 November. **Empty memory goes back while the game waits for a block** (on in the beta). **The driver's compiler keeps going when its memory is refused** (always active), a guard he wrote after a crash in the town.
- **Stored graphics are marked by the code that made them, not by the app file** (on in the beta in our rebuilt version; his idea and [first tool](https://github.com/waveydude/Eglantine-PS5-/commit/2ca0fdb), 11 November). His logs had shown that every new build threw the stored graphics away, so the graphics step of a first start took him 158 to 305 seconds instead of 36 to 38. His method is meant to stop that after an update that leaves that code alone. It has not been checked for the beta.
- **The cause of his freezes of about a second** (13 November, [write-up](docs/waveydude/stalls-driver-cache-2026-11-13.md)). The app wrote a file of 123 MiB during play, which took 24 to 55 seconds. In his own test, one run each, the windows with a frame of about a second went from 17 to 1. The beta writes that file eight times less often, a milder form of his fix.

### Speed: what he found and measured

- **A needless wait in the drawing, found and published first** (22 November). The emulator reused an old answer to the question whether a draw reads what it is drawing on, and stopped the graphics chip too often. His patch asks again for every draw. In our tests of his patch in the town it was faster in 12 of 12 pairs. The costs we noted then: more raw flashes on arrival and some very long graphics jobs. The beta has our later version of the same change (`EDEN_UP_FEEDBACK_EXACT`, 12 December).
- **He then measured our version too:** +2.1 fps standing and +2.85 walking in the field, docked, on 9.40, 3 starts per side ([#115](https://github.com/Vampinity/GreenHatBoy/pull/115), 14 December, approved and still open). He calls it a lead, not a verdict.
- **He showed that park wait helps on a TV.** The code is DuskDarf1's (Lichii), not his. His test: walking the field 18.45 to 21.16 fps, the area after the field 13.30 to 16.15, docked, on 9.40, 8 starts against 8, every start with it faster than every start without ([#112](https://github.com/Vampinity/GreenHatBoy/pull/112), 13 December, approved and still open). Measured on the alpha, without a picture check.
- **Frame generation roughly halves the real frame rate** in a heavy view: 11 to 12 fps against 22 to 28.

### Tests

- **A 2.3-hour session from a new game without a crash** (14 November, on 13.60, his own build, about 38 minutes of it paused). Earlier, one session ran 24 minutes through later areas without a crash.
- **72 runs with logs:** 13 play sessions and starts on 11 and 13 November (eleven on 13.60, about 5.5 hours in all, and two starts on 9.40), 6 microphone sessions, 24 scripted starts of our wait-settings test on 9.40 without a crash ([#53](https://github.com/Vampinity/GreenHatBoy/pull/53)), and 29 more in the two open pull requests.
- **The black screen on 9.40 is a first start that hangs** on an empty graphics store, not a firmware limit. His tests showed it.
- **A counter in our memory ledger went below zero** in all his 13.60 runs. Our bug; his logs showed it.
- **His full memory build, tested here as T125:** on our pause-menu route it deleted about 22% less and left more memory free, at the same speed (one run each).
- **He reports a bad result as fast as a good one.** When his own branch crashed two minutes in, he asked us to hold off. He shares save slots so we can test past our own route.

### Tools and reviews

- **The scorer and the route check that all three of us use are his** ([`tools/stk/`](tools/stk/)). GrowingBlackBeans built the rest around them. His check of the stored graphics was added on 25 November ([#32](https://github.com/Vampinity/GreenHatBoy/pull/32)).
- **His reviews found real faults in the shared tools:** builds that could not be told apart in the score (pull request 11), runs with mixed settings ([#18](https://github.com/Vampinity/GreenHatBoy/pull/18)) and a memory count that could mislead ([#26](https://github.com/Vampinity/GreenHatBoy/pull/26)). For [#111](https://github.com/Vampinity/GreenHatBoy/pull/111) he read the numbers again from the run files.
- **A flash counter** (pull request 29, merged 21 November), used in our later test builds.

### Good work of his that is not switched on in the beta

- **Refusal fit** ([#44](https://github.com/Vampinity/GreenHatBoy/pull/44), merged 3 December, not in the beta). Free only the memory that is needed, not 64 MiB each time. In the town, frames over 250 ms went from 37 to 2 on his 9.40 console. GrowingBlackBeans repeated it on the field route: 0 refused memory requests in 8 starts, against 5 to 21 in each start without.
- **Playing by humming into the controller** ([his note of 14 November](docs/waveydude/ocarina-mic-2026-11-14.md), not in the beta). On 20 November it worked in the game on his 9.40 console, with a small extra change to the game itself.
- **Memory of their own for big requests** (`EDEN_HEAP_LARGE_KIB`, in the beta's code but off; his commit of 9 November). A large request gets its own memory, which goes straight back when freed. On his console, from the same save, free memory after loading the first village went from about 200 MiB to 1.9 GiB. Our short walks showed no gain. The bigger table behind it, 8,192 entries on his advice, is in.
- **Two frames ahead, each with its own guard** ([his note of 12 November](docs/waveydude/two-frame-guard-2026-11-12.md), off). GrowingBlackBeans measured that it halves the big flashes, but two frames ahead still flickers more than one.
- **Packing memory without leaving holes** (off). He found that memory was not full but full of holes: 430 to 1,340 MiB free, with the largest piece only 1 to 8 MiB. His check showed the same picture at our own crash at the field.
- **More from his long sessions, all off:** unused textures, deleted buffers and images freed early, a big shadow image kept at one size, a pause menu that no longer throws textures away, fewer repeated texture requests, and slower retries for refused textures.

## Standing on other people's work

Code from these projects is ported into the build, most of it behind switches that are off by default. Each port is named in the build notes.

- **[viejunerd](https://github.com/viejunerd)**: the EglantinePS5 NUP build this project is based on, a crash fix, and the ReserveOver memory fix. His repo also hosted the thread where this project grew.
- **[heydemoura](https://github.com/heydemoura)**: EglantinePS5, the PS5 app this all runs in. Ported from his code: games that need no key or firmware files start without them (his PR #94), and two changes to how the graphics work is split and handed over.
- **[Djihads80](https://github.com/Djihads80) and the Eglantine team**: the emulator core, and translating new shaders on separate threads. **The Eden team** before them.
- **AngelXex**: named in EglantinePS5 itself as the maker of the PS5 port.
- **BlackBearReloaded**: ProsperoEden and the PS5 app base the app is packaged with. 22 ports from ProsperoEden: memory cleanup, the pipeline cache, image pages, texture decoding and command reading ahead. **drakmor**: ShadowMountPlus.
- **EdGlantine-PS5**: skipping out-of-date texture uploads (the speed gain in the default settings) and a faster shader lookup.
- **[Frizti](https://github.com/Frizti) / [Fritchii](https://github.com/Frizti/Fritchii)**: the shader preparation idea, the whole-game shader recipe, the usage tracker, the water flicker fix, and several speed ideas.
- **Dark**: the Dynamic FPS patch for this game, which came to us through Frizti. It is on in the beta. It adds no frames, but it is made to keep the game at its normal speed down to 20 fps.
- **[zortos293](https://github.com/zortos293) and the Lichii contributors**: the movie fixes, the shader preparation idea (zmckenney), a faster path for repeated draws, and many more ported ideas. jpkto, for the upload batching. Lucas Borges (lucastaonline), DahBard, skolvolt and DuskDarf1, for the draw and wait changes ported in T182 and T183. Liomar Oliveira, Julius Bairaktaris, stephenjayakar, RomainROCH, nemiward, janvitos, danieljesus, Danny Ng and ronaldpena007-ops, for the JIT, log, plant shadow, texture and render pass changes ported in T184.
- **[mihawk-99](https://github.com/mihawk-99)**: PS5_Lichii and the PS5 graphics driver work; ported from it: memory held by idle parts given back, and the JIT's rarely used code moved aside.
- **PlayTendoh**: PS5 graphics driver changes for submitting and waiting.
- **exploitizm**: the PS5 driver path that draws the leaves and plants.
- **notquiteog (Dragoon)** and **NX2navi**: the fix against bright flashes that GrowingBlackBeans brought in.
- **[Duck912](https://github.com/Duck912)**: the frame wait that removed the dark flashes.
- **[lethevimlet](https://github.com/lethevimlet)** (oot-bc250), **justin-wq1337** (the audio crackle fix), **javocsoft**, **kraibse**, **cLohan**, **nxnative**, **yuri2301** (frame overlap reads) and **CHI-GETSU** (smaller host thread stacks): ideas and fixes named in the build notes.
- **Testers who sent logs**: [Alecsg09](https://github.com/Alecsg09), [remolatron](https://github.com/remolatron), [phtibuios-stack](https://github.com/phtibuios-stack).
- Everyone else whose code is in the build. The emulator underneath has many authors; their names are in the source files of each build.

Most of the new code is written with Claude, some first drafts with ChatGPT. Every build is tried on a real console before it goes up, and the notes for each build say which changes are not tested yet.
