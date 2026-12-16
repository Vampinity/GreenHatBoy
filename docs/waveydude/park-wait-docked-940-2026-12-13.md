# Park wait on the alpha T186, docked, on waveydude's 9.40 (13 Dec 2026)

waveydude, 13 Dec 2026. Park wait (`EDEN_UP_L1639_PARK_WAIT=1`) added alone to the control, 8 starts against 8, read against its own controls only. This is the docked check that GBB's PT read (#111) names as still open for park wait. Two sittings the same afternoon: C p p C p C C p, then p C C p C p p C, plus one replacement start (see below).

## Setup (from the logs, every start)

| | |
|---|---|
| Build | alpha T186, `01.219.028 (Nov 14 2026 23:24:15)` (boot trace) |
| Env | the alpha's own `env.txt` + the harness lines (`EDEN_TEST_DISCARD_SAVE`, `EDEN_TEST_BOOT`, `EDEN_TEST_SCRIPT`); arm p adds `EDEN_UP_L1639_PARK_WAIT=1` and nothing else. Swap-ahead 12288 (the alpha's value; this is not a 13.x console) |
| Console | base Digital PS5, firmware 9.40, console mode `Docked` (launch line in every start) |
| Route and save | `field-to-past-field` (sha1 c4fada64155f), from my save at the route's first point, save discarded after each start |
| Store | `prep_5093ab9e`, reused (80,979 known, 0 left) in every start |
| Base check | `tools/stk/base_check.py` with the arm map: **17 of 17 on the control's base** |
| Arm proof | every p start has the first-park line in `eden_log` and the `EDEN_ENV` echo in `heap.log`; no control has either (checked by the runner after each start) |

## Per start (stk_score 10)

| start | arm | field walk fps | after the field fps | worst frame after the black ms | load s | refusals | s under 16 MiB | ended |
|---|---|---|---|---|---|---|---|---|
| 01 | C | 17.62 | 13.50 | 3300 | 20.4 | 193 | 102 | finished the route, closed on the quit file |
| 02 | p | 20.41 | 16.20 | 4360 | 17.4 | 98 | 96 | finished the route, closed on the quit file |
| 03 | p | 21.19 | 16.25 | 4947 | 11.5 | 83 | 92 | finished the route, closed on the quit file |
| 04 | C | 18.64 | 13.40 | 5570 | 23.8 | 208 | 112 | finished the route, closed on the quit file |
| 05 | p | 21.05 | 16.30 | 4394 | 10.5 | 106 | 92 | finished the route, closed on the quit file |
| 06 | C | 18.49 | 13.25 | 4645 | 8.4 | 79 | 74 | finished the route, closed on the quit file |
| 07 | C | 18.52 | 13.10 | 4119 | 20.7 | 154 | 90 | finished the route, closed on the quit file |
| 08 | p | 21.37 | 16.10 | 3530 | 9.6 | 40 | 92 | finished the route, closed on the quit file |
| 09 | p | 21.13 | 15.50 | 4475 | 11.9 | 76 | 102 | finished the route, closed on the quit file |
| 10 | C | 18.34 | 13.10 | 5656 | 18.1 | 89 | 74 | finished the route, closed on the quit file |
| 11 | C | 18.41 | 13.40 | 4580 | 10.6 | 111 | 82 | finished the route, closed on the quit file |
| 12 | p | 21.79 | 16.10 | 4016 | 9.9 | 55 | 106 | finished the route, closed on the quit file |
| 13 | C | 18.39 | 13.30 | 4971 | 10.4 | 112 | 82 | finished the route, closed on the quit file |
| 14 | p | 21.10 | 15.00 | 4898 | 10.3 | 37 | 106 | finished the route, closed on the quit file |
| 15 | p | - | - | - | - | - | - | route lost at the gate wait (rerun as 17) |
| 16 | C | 18.62 | 13.30 | 5098 | 9.2 | 143 | 60 | finished the route, closed on the quit file |
| 17 | p | 21.94 | 16.30 | 2916 | 11.6 | 59 | 96 | finished the route, closed on the quit file |

## Result, 8 completed controls against 8 completed p starts (15 left out, see below)

| | C (8) | p (8) | |
|---|---|---|---|
| field walk fps, median [range] | 18.45 [17.62-18.64] | 21.16 [20.41-21.94] | **p above every control**, +2.7 fps (+15 %) |
| after the field fps | 13.30 [13.10-13.50] | 16.15 [15.00-16.30] | **p above every control**, +2.9 fps (+21 %) |
| worst frame after the black ms | 4808 [3300-5656] | 4377 [2916-4947] | overlap, p's median lower |
| load s | 14.4 [8.4-23.8] | 11.0 [9.6-17.4] | overlap |
| refusals | 127.5 [79-208] | 67.5 [37-106] | overlap, p lower (permutation p 0.003) |
| seconds under 16 MiB | 82 [60-112] | 96 [92-106] | overlap, p leans higher (96 v 82, permutation p 0.058) |

- **Calls:** park wait **GAINS** on the field walk and after the field, docked, on the alpha base: all 8 p above all 8 controls on both, exact permutation p 0.00016 (the floor for 8 v 8, 1 in 6,435 one-sided), under D's bar of 1 in 400. The size matches GBB's handheld PT read on 13.60 (+17 %, #111).
- **Costs:** none shown on the worst frame after the black (p's median is lower, ranges overlap), refusals (p lower) or crashes (none in 17 starts). The one number leaning the wrong way is seconds under 16 MiB (p 96 v C 82, overlapping, p 0.058): a watch item, not a call.
- **The lost start (15, p):** all three steer legs and the first checks were met, then the picture wait for the gate's black screen timed out (`wait_timeout line=92 at=152.8`, best 100 of 60 looks), the route stopped, and the start never reached the gate load. No control lost its route (0 of 8). One start can't say whether park wait or chance did it. By the rules (a start must complete) it doesn't count and was rerun as start 17; it is packed and reported.

## Not covered, so read these as open

- **No picture check.** I have no capture of these starts, so the garbage frames, dropouts and white patches the earlier park wait reads saw in some p starts weren't looked for. Nothing in the logs shows them, which isn't the same.
- **Crash in the town load.** The route ends after the gate load, so the town-load crash seen once in 26 park wait starts on T191 isn't in reach of this route.
- **No clean restore between starts.** The runner I used doesn't restore the whole cache from a seed before each start (the batch D runner did). `own_records` drifts upward over the sittings in both arms, and the order mixes the arms, so it can't make p look better, but it isn't the same cold-seed setup as D. The scorer labels none of these starts "control eligible" for that reason; it doesn't change the 17 of 17 base check.
- **9.40 only**, one console, one route, one save.

Runs: `runs/waveydude/2026-12-13-pwDk940-01-C` ... `-17-p`, packed with `tools/stk/pack_run.py` (its audit passed) and scanned once more by hand for paths, addresses, e-mail and profile ids (none found).
