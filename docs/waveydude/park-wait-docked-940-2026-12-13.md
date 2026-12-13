# Park wait on the alpha T186, docked, on waveydude's 9.40: sitting 1 (13 Dec 2026)

waveydude, 13 Dec 2026. Park wait (`EDEN_UP_L1639_PARK_WAIT=1`) added alone to the control, 4 starts against 4, read against its own controls only. This is the docked check that GBB's PT read (#111) names as still open for park wait. A second sitting of 4 + 4 follows and will be added here, so the 4 v 4 below is a count.

## Setup (from the logs, every start)

| | |
|---|---|
| Build | alpha T186, `01.219.028 (Nov 14 2026 23:24:15)` (boot trace) |
| Env | the alpha's own `env.txt` + the harness lines (`EDEN_TEST_DISCARD_SAVE`, `EDEN_TEST_BOOT`, `EDEN_TEST_SCRIPT`); arm p adds `EDEN_UP_L1639_PARK_WAIT=1` and nothing else. Swap-ahead 12288 (the alpha's value; this is not a 13.x console) |
| Console | base Digital PS5, firmware 9.40, console mode `Docked` (launch line in every start) |
| Route and save | `field-to-past-field` (sha1 c4fada64155f), from my save at the route's first point, saved discarded after each start |
| Store | `prep_5093ab9e`, reused (80,979 known, 0 left) in every start |
| Base check | `tools/stk/base_check.py` with the arm map: **8 of 8 on the control's base** (4 "control base", 4 "control base + arm") |
| Arm proof | every p start has the first-park line in `eden_log` and the `EDEN_ENV` echo in `heap.log`; no control has either (checked by the runner after each start, and again here) |
| Order | C p p C p C C p (each arm's mean place 4.5) |

## Result (stk_score 10, per start)

| start | arm | field walk fps | after the field fps | worst frame after the black ms | load s | refusals | s under 16 MiB |
|---|---|---|---|---|---|---|---|
| 01 | C | 17.62 | 13.50 | 3300 | 20.4 | 193 | 102 |
| 02 | p | 20.41 | 16.20 | 4360 | 17.4 | 98 | 96 |
| 03 | p | 21.19 | 16.25 | 4947 | 11.5 | 83 | 92 |
| 04 | C | 18.64 | 13.40 | 5570 | 23.8 | 208 | 112 |
| 05 | p | 21.05 | 16.30 | 4394 | 10.5 | 106 | 92 |
| 06 | C | 18.49 | 13.25 | 4645 | 8.4 | 79 | 74 |
| 07 | C | 18.52 | 13.10 | 4119 | 20.7 | 154 | 90 |
| 08 | p | 21.37 | 16.10 | 3530 | 9.6 | 40 | 92 |

| | C (4) | p (4) | |
|---|---|---|---|
| field walk fps, median [range] | 18.50 [17.62-18.64] | 21.12 [20.41-21.37] | **p above every control**, +2.6 fps (+14 %) |
| after the field fps | 13.32 [13.10-13.50] | 16.23 [16.10-16.30] | **p above every control**, +2.9 fps (+22 %) |
| worst frame after the black ms | 4382 [3300-5570] | 4377 [3530-4947] | overlap, same median |
| load s | 20.6 [8.4-23.8] | 11.0 [9.6-17.4] | overlap |
| refusals | 173.5 [79-208] | 90.5 [40-106] | overlap, p leans lower |
| seconds under 16 MiB | 96 [74-112] | 92 [92-96] | overlap |

- **Calls:** park wait **GAINS** on the field walk and after the field, docked, on the alpha base (all 4 p above all 4 controls on both; exact permutation p 0.0286 two-sided, the floor for 4 v 4, 1 in 70 one-sided). Nothing moved the wrong way: the worst frame after the black isn't longer, refusals don't rise (they lean lower), and 8 of 8 starts finished the route and closed on the quit file.
- The size matches GBB's handheld PT read on 13.60 (+17 %, 22.6 v 19.3, #111); this is the docked, 9.40 half.
- 4 v 4 can't reach the bar of under 1 in 400 that D used; the second sitting takes it to 8 v 8 (floor 1 in 12,870).

## Not covered, so read these as open

- **No picture check.** I have no capture of these starts, so the garbage frames, dropouts and white patches the earlier park wait reads saw in some p starts weren't looked for. Nothing in the logs shows them, which isn't the same.
- **Crash in the town load.** The route ends after the gate load, so the town-load crash seen once in 26 park wait starts on T191 isn't in reach of this route.
- **No clean restore between starts.** The runner I used doesn't restore the whole cache from a seed before each start (the batch D runner did). `own_records` drifts from 1304 to 1353 over the sitting, in both arms, and the order mixes the arms, so it can't make p look better, but it isn't the same cold-seed setup as D.
- **The scorer labels none of these starts "control eligible"**, because of that restore; it doesn't change the 8 of 8 base check.
- **HDMI:** the cable was plugged and unplugged by hand during the sitting. Every start's launch line says `Docked`; I don't know at which starts the cable was out.
- **9.40 only**, one console, one route, one save.

Runs: `runs/waveydude/2026-12-13-pwDk940-01-C` ... `-08-p`, packed with `tools/stk/pack_run.py` (its audit passed) and scanned once more by hand for paths, addresses, e-mail and profile ids (none found).
