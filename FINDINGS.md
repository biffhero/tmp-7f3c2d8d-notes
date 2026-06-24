# 0DTE SPX Iron-Fly / Splat — Research Findings

**Sample:** Aug–Oct 2025, 65 trading days (FRED-complete, gamma populated). Backfill in
progress to Jan 2023 → present (~800 days) to firm up the numbers across regimes.
**Convention:** all P&L marked at bid/ask mids; defined-risk margin = `count × width × 100 − credit`.
**Status:** indicative, not proven — 65 days, one buyer's-market quarter (Oct 10 crash). Treat as hypotheses pending the backfill.

## OUT-OF-SAMPLE VERDICT (854-day backfill, 2023–2026) — read this first

The 65-day numbers below were validated on the full 853-day sample. Result: **the afternoon
edge is REAL and survives every regime, but the spectacular Sharpes were a small-sample mirage.**

| System (1400→1530)         | IS Sharpe | OOS Sharpe | OOS g(½) | OOS total    | CVaR |  f\* |
|----------------------------+-----------+------------+----------+--------------+------+------|
| 3x20 (best static)         |      2.19 | **0.82**   |    0.10% | +$42,931     | −48% | 0.25 |
| 1-splat 50w                |      1.93 | 0.61       |    0.05% | +$23,007     | −41% | 0.26 |
| 9-splat 50w                |      1.73 | 0.44       |    0.03% | +$113,858    | −42% | 0.19 |
| 9-straddle 0931 +$200 PT   |      2.92 | **1.20**   |    0.12% | +$70,100     | −3%  |  1.5 |
| 3-straddle 1400 (adaptive) |      4.62 | **1.53**   |    0.17% | +$18,127     | −4%  |  1.5 |
| 9-straddle 1400 (adaptive) |      3.96 | **−0.71**  |       0% | **−$23,979** | −2%  |    0 |

- **Held:** edge stays positive across 2023–2026; structural rankings hold (3x20 best static;
  adaptive re-center adds Sharpe 1.2–1.5 vs static 0.4–0.8; afternoon-only; tiny adaptive CVaR).
- **Mirage:** Sharpes deflated 2–3×; the 9-straddle-afternoon flipped NEGATIVE OOS (overfit, as
  the f\*-pegged/CVaR-tiny warning predicted); static f\* fell 0.84→0.25.
- **½%/day is NOT supported OOS.** Realistic safe-sizing return is **~0.10–0.17%/day** (≈28–53%/yr
  compounded) — a real, fundable edge, not the moonshot.
- **Trustworthy floor:** the **3x20 static** (low-turnover, friction-survivable, ~0.10%/day OOS).
  The adaptive standouts are higher-Sharpe but mids-only — friction (heavy re-splat turnover) is
  the remaining gate. (Reproduce: `scripts/run_validation_full.sh`.)
- **Iron condors (`run_condor_full.sh`, 853d) are the WEAKEST family OOS.** Best is 14:00 B30/W50:
  84% win but Sharpe only 0.57, g(½) 0.04%, CVaR −27%. The OTM shorts win often but collect almost
  nothing ($30–300), so payoff W/L is 0.2–0.7 and PF barely 1.1 — the accuracy trap proven at scale.
  Tail is *wider* than the alternatives, not tighter. "Wide profit zone = resilient" was illusory.
- **OOS family ranking:** adaptive straddle (1.2–1.5, mids) ≈ TDIF (1.46, real-net) > 3x20 splat (0.82) > condor (0.57) > Bizarro+SL (0.20).
- **Bizarro (long fly + PT, `run_bizarro_*.sh`):** "BTO what TDIF sells." Naked +$200 PT = high hit-rate (83%) but a *loser* (PF 0.94, W/L 0.19) — the PT flips the long to negative skew. "Steroids" (lower PT / more leverage) makes it WORSE (PT$25 → 94% hit, W/L 0.05, Sharpe −0.81). The FIX is the opposite: **high PT + hard SL.** PT$400/SL$600 flips it green (+$5,972, Sharpe 0.20, PF 1.03) and tames the tail (CVaR −49%→−16%, maxDD halved) — but the edge is thin (g½ ~0.01%) and turnover-/friction-exposed. Real but small.
  - **Leverage sweep (matched PT:SL=0.67, 1×→16×, `run_bizarro_lev.sh`) refutes "speed up":** tightening the thresholds drives the +PT/−SL split from 58/42 (1×, edge present) straight to 50/50 (noise), so Sharpe falls from +0.20 (1×) to negative. The long's edge is in the BIGGER moves — tiny-threshold exits sample random noise, not gamma. **Best Bizarro = 1× (wide goal, hard stop, NO leverage).** Speed/leverage = levered coin-flip.
- **TDIF intraday-path capture planned** (`analysis/tdif_capture_plan.md`): screenshot+Vision-OCR the daily Zoom P&L → minute CSV, to model the green→red give-backs the end-of-day record hides.
- **Scaled-in 5-fly (`run_scalein.sh`, one 50w ATM fly every ~5 min, PT $1k/SL $2.5k, flat by 15:30) — TIMING is the lever, not the structure.** PT/SL ratio sets a 71.4% breakeven win-rate.
  - *Morning ladder (9:31–9:50)* = no-edge zone both directions: SHORT hits 73% → barely green (+$8.5k, Sharpe 0.09); LONG hits 66% → loses (−$34.8k, Sharpe −0.34). August long looked great (Sharpe 5.86) → deflated to −0.34 OOS = one month's variance.
  - *Afternoon ladder (14:00–14:20, exit 15:30), SHORT* = **REAL EDGE, full 853 days: Sharpe 1.46, Sortino 1.75, g(½) 0.29%/day, acc 74%, PF 1.24, SL only 20%, CVaR −14%, maxDD $17.4k, +$125k.** Same barriers that lost −$34k in the morning. Moving the ladder into the afternoon theta window halved the short SL rate (27%→20%) and cleared the breakeven bar. Competitive with the best on the board AND it is itself a genuine scale-in (the mechanic TDIF makes hard). Run: `bash scripts/run_scalein.sh "2023,2024,2025,2026" short "14:00:00,14:05:00,14:10:00,14:15:00,14:20:00"`.
  - *Count, afternoon PT/SL, ranked by g(½) not totals* — **9×50 (9 flies, 14:00→14:40) leads: g(½) 0.32%, Sharpe 1.54, CVaR −9%, f\*=2.20** vs 5×50 (0.29%, 1.46, −14%, 1.26). Trade-off: 9×50 compounds a bankroll faster but its per-margin ROM is lower (323% vs 505%) and Kelly wants 2.2× leverage — even **half-Kelly f(.5)=1.10 > 1.0**, because the SL caps the real loss so far below the $44.7k margin that >1× is growth-optimal (the −9% CVaR is what buys the room; it leans entirely on the SL holding). Bankroll-constrained → 9×50; margin-constrained → 5×50. *Total $ rises trivially with fly count — not the metric.*
  - **METHOD FIX:** the above only surfaced after raising the `full_stats.sh` Kelly grid cap **1.5→8.0**. The old 1.5 cap had clipped 9×50's f\* to a false 1.50 (g½ 0.24%); true f\*=2.20. Never clip f\* at a low ceiling — `scripts/restat.sh <tag…>` re-runs stats from saved `analysis/replay_<tag>.csv` dumps without re-simulating. Per-day streams are now dumped by `run_scalein.sh` (arg7 TAG); replay/learning tools: `scripts/kelly_replay.py` (static convergence chart) and `scripts/kelly_app.py` (interactive walk-forward portfolio).
- **TDIF on our own engine — first like-for-like vs us** (`scripts/convert_tdif.sh` → `analysis/replay_tdif.csv`, 653 trades Aug-2023→2026 at $20k/ladder; `scripts/kelly_app.py tdif 100000`): **TDIF's raw per-unit Sharpe = 1.68** (1 ladder/day), **beating our best `aft50pt` afternoon 5-fly (1.46)** — TDIF is the tighter raw system. Sharpe/Sortino/vol are margin-independent, so 1.68 holds regardless of the $20k assumption.
  - **MAX DRAWDOWN is the "don't do that" gate the reward stats hide.** Scaling TDIF up via Kelly/confidence looks gorgeous (g 0.4%/day, annROC 176–198%, Sharpe ~1.5–1.6) but the peak-to-trough is ruin: **−71% (half-Kelly), −91% (full), −97% (full-margin deploy).** Only the unlevered **1-ladder/day is holdable (−26% maxDD)**. On a high-Sharpe system the levered Kelly books over-bet into unsurvivable drawdowns — maxDD, not g/Sharpe, is the decision gate. The `kelly_app` now shows maxDD per book + a buying-power cap + a +1-unit/day slew + dual-count confidence as the layered defenses.

## Central thesis

**The edge is the late-afternoon theta window, not the structure.** A short iron-fly /
splat held ~14:00→15:30 ET harvests rapid power-hour theta decay against a calm tape.
The *same* structure held at any other time loses. Structure choice (count, width) is a
second-order optimization *within* that window.

## The one finding that dominates everything: timing

Same 1/3/5/7/9-splat (50-wide), five windows, full 65-day sample:

| Window                        | Sharpe           | Kelly f\* |     g\*(½) | CVaR (%margin) | Tradeable? |
|-------------------------------+------------------+-----------+------------+----------------+------------|
| open → close                  | −2.6 to −2.7     |      0.00 |         0% | −73 to −81%    | No         |
| 10:00 → close                 | −1.0 to −1.1     |      0.00 |         0% | −70 to −76%    | No         |
| **open → 11:00** (90-min AM)  | **−2.9**         |      0.00 |         0% | −48%           | No         |
| **10:00 → 11:30** (90-min AM) | −1.7 to −1.9     |      0.00 |         0% | −50%           | No         |
| **14:00 → 15:30** (90-min PM) | **+1.7 to +2.2** | 0.56–0.90 | 0.42–0.66% | −29 to −48%    | **Yes**    |

- **It is NOT the 90-minute duration.** Morning 90-min windows are red (open→11:00 is the
  single worst Sharpe found, −2.9). Only the *afternoon* 90-min works. The magic is being
  short premium when theta bleeds fastest AND realized vol is lowest — the last ~2 hours.
- **Two stacked timing effects:** later entry (open→10:00 halves the damage) AND short hold
  out-by-15:30 (dodges close gamma). Neither alone reaches green. Not yet isolated cleanly
  (would need 14:00→close and 10:00→15:30).

## Master scoreboard (14:00→15:30 unless noted; 65 days)

| System                      | Total     | Edge    | Acc |   PF |   Sharpe | Sortino |  f\* |      g(½) | CVaR | maxDD   |  ROM |
|-----------------------------+-----------+---------+-----+------+----------+---------+------+-----------+------+---------+------|
| 3-splat **20w** 14:00→15:30 | +$7,593   | +$117   | 65% | 1.39 | **2.19** |    2.99 | 0.56 | **0.66%** | −48% | $3,862  | 198% |
| 1-splat 50w 14:00→15:30     | +$4,453   | +$69    | 66% | 1.38 |     1.93 |    2.61 | 0.84 |     0.52% | −32% | $2,948  | 103% |
| 3-splat 50w 14:00→15:30     | +$12,531  | +$193   | 68% | 1.38 |     1.88 |    2.54 | 0.84 |     0.49% | −32% | $8,625  |  99% |
| 9-splat 50w 14:00→15:30     | +$26,190  | +$403   | 74% | 1.37 |     1.73 |    2.34 | 0.90 |     0.42% | −29% | $19,610 |  79% |
| BTO straddle open→close     | +$116,693 | +$1,795 | 46% | 1.35 |     1.39 |    3.61 | 0.13 |     0.40% | −85% | $92,319 | 583% |
| TDIF (Dale, **653 trades**) | +$177,488 | +$272   | 61% | 1.30 |     1.46 |    2.00 | 0.56 |     0.29% | −39% | $53,994 | 887% |

Untradeable (f\*=0): all open/10:00 short systems, both 90-min AM windows (see scripts).

## Structure conclusions (within the afternoon window)

- **Count is second-order.** Within a window all counts cluster within ~0.1 Sharpe. Fewer
  flies = higher ROM *and* higher Sharpe (1-splat best); more flies buy win-rate (66→74%)
  and absolute size at declining efficiency. The off-ATM flies are correlated, lower-
  expectancy bets, not diversification. **9× a 1-splat (stacked ATM) beats 1× a 9-splat**
  on ROM/Sharpe but concentrates the tail.
- **Width is the growth lever — and the key tradeoff.** Tight wings (3x20) give the highest
  Sharpe (2.19) and g(½) (0.66%/day) of any system — but a *deeper* relative tail
  (CVaR −48% vs −32% for 50-wide), because the small cap is a big fraction of the small
  margin. **Tight wings = growth; wide wings = tighter CVaR-of-margin. They pull opposite ways.**
- **Accuracy ≠ edge.** 10:00→11:30 has 65% win rate and still loses (PF 0.73). Short premium
  is high-accuracy/low-payoff; long premium (BTO straddle) is low-accuracy/high-payoff. Edge
  and PF are signal; accuracy is noise.

## Adaptive re-splat (straddle-spaced, re-centered) — the resiliency upgrade

The "N-straddle": at 0931 sell N iron flies spaced by `floor(straddle/5)*5`, wings =
`min(50, spacing-5)` (largest non-cannibalizing). As the straddle decays, re-splat DOWN on
each lower 5-bucket; re-splat UP only $1 past the next boundary (hysteresis kills the
29.99↔30.01 whipsaw); re-center on every re-splat. (`scripts/sim_3straddle.py`)

The re-center is a rule-based version of Dale's chase, and it's a dramatic RISK upgrade over
the static splat at the bell (0931→close):

| 0931→close              | Total     | Sharpe |  f\* | CVaR | maxDD    | ROM   |
|-------------------------+-----------+--------+------+------+----------+-------|
| 3-splat **static**      | −$46,883  | −2.68  |    0 | −81% | $57,582  | −465% |
| 3-straddle **adaptive** | −$651     | −0.36  |    0 | −30% | $4,043   | −18%  |
| 9-splat **static**      | −$112,095 | −2.62  |    0 | −73% | $142,422 | −403% |
| 9-straddle **adaptive** | +$9,371   | +2.66  | 1.5+ | −5%  | $2,618   | +65%  |

- Adaptive machinery turns a bell-entry catastrophe into breakeven (3) or **green (9)**.
- **Count × hold interaction:** short afternoon hold favors FEW flies (price can't travel far);
  all-day hold favors the WIDE 9-tent so the close still lands on a body after big moves. The
  original "9-splat = resiliency" intuition was right — but only the adaptive re-splat realizes it.

**Daily +$200 exits** (~1% of margin — bank the goal, step aside):

| 9-straddle 0931→close | Total        |   Sharpe |       PF |     Acc | maxDD      |
|-----------------------+--------------+----------+----------+---------+------------|
| no exit               | +$9,371      |     2.66 |     3.32 |     65% | $2,618     |
| **+$200 hard PT**     | **+$11,155** | **2.92** | **4.12** | **69%** | **$2,295** |
| +$200 floor/trail     | +$8,744      |     2.48 |     3.39 |     66% | $2,315     |

- The hard +$200 PT improves the 9-straddle on **every axis** (return ↑, Sharpe ↑, win-rate ↑,
  drawdown ↓): it banks midday green before the afternoon gives it back, and quits early (fewer
  re-splats). The trail gives back more than the clean cut.
- The 3-straddle stays sub-zero under any exit (narrow tent can't get green enough).
- **Best all-day candidate: 9-straddle + hard +$200 PT.**
- The afternoon 3-straddle (1400→1530, no exit) posts the highest mids-Sharpe of anything
  (4.62, g(½) 0.78%, CVaR −6%, maxDD $440) — but is the most fill-sensitive (see caveat).

**CAVEAT — load-bearing:** all re-splat results are MIDS-ONLY. Re-splatting churns hundreds of
leg-fills/day (a 9-straddle is 36 legs; ~8 bucket-crossings → ~600 leg-fills); commissions alone
(~$300/day) plus any spread cost likely exceed the +$144–172/day edge. The ratios are a
friction-free fantasy until haircut-tested. The low-turnover **static afternoon** structures
(1-/3-splat, zero re-splats) are the ones most likely to survive real costs.

## The decay-trigger short splat — VRP timed by decay, not by the clock

This section consolidates the trigger-system research that grew out of the BTO-straddle
flip exploration (origin notes: `analysis/flip_system.md`, now superseded). It is
self-contained: a reader can act on it without the scratch notes. Sample is the same
Aug–Oct 2025 quarter (65 days) on the mids convention at the head of this document, with
a friction sanity-check called out where it changes a ranking (per `g_half_definition.md`
v1 Section 6 — friction is a coarse, non-gating approximation; mids is the working basis).

**HONEST HEADLINE (post-2026-06-07 correction).** The honestly-marked decay trigger
delivers **g(½) ≈ 0.04–0.05%/day** at half-Kelly (1×20 / 3×20). This is *below* the
**3×20 static** out-of-sample result already on this board (**~0.10%/day**, the
trustworthy floor in the OOS verdict). The trigger's value is **structural — crash
avoidance / day selection — not a growth improvement over the best static system.** The
older "1.16–1.23%/day clears 1%/day" figures from the exploration were an artifact of a
truncated exit (the engine marked at the last bar all legs still quoted, hiding the OTM
wing's full blow-through); honestly marked at the 16:00 cash-settlement intrinsic with
zero exit friction (0DTE SPXW settles — there is no closing trade), the true number is
the 0.04–0.05% above. Those superseded figures are **not** results and are not carried
forward here.

### 1. The edge is the variance risk premium — NOT mean-reversion

The edge is the **variance risk premium (VRP)**: insurance buyers overpay, so implied vol
exceeds realized vol more often than not. This is an *options* edge, not a directional or
mean-reversion bet — a move in *either* direction makes a long position green through
gamma, not delta. We cannot know a priori which days are the move days; a short premium
position wins only because the overpay is the common case. **Do not frame this as
mean-reversion and do not frame it as a stillness bet** — both mis-state the mechanism.

### 2. Structure: narrow 3×20 wins; the 9-splat is a margin trap on crash days

Structure dominates the result, and the 9-splat is a trap. Its ~$26k margin makes a single
October crash day a **−$26,740** session, and most 9-splat configurations finish the
quarter negative. The narrow **3×20** (~$2k margin) caps even crash days at roughly
**−$1,600 to −$2,500** and sits at the top of every ranking. At equal capital the absolute
tails are similar, but the 3×20's return-per-margin is roughly **15× higher** — and
because g(½) and ROM are already per-margin, they *are* the normalized comparison. This
agrees with the static-splat finding elsewhere on this board (3×20 is the best static
structure); the trigger does not overturn it.

The small-sample mirage applies here exactly as the OOS verdict warns: g(½) deflated
roughly **5×** from the August-only number to the quarter (≈13.85 → ≈2.7 on the
pre-correction mids basis). **Trust the ranking, not the absolute level.**

### 3. Decay trigger vs the fixed 14:00 clock — the trigger's crash-avoidance is the edge

The position is entered when the ATM straddle has **decayed to a fraction (FRAC) of its
opening value**, rather than at a fixed wall-clock time:

- A **moving (re-centered ATM) straddle** always decays toward zero by expiry, so FRAC
  merely sets the entry *time* (≈√(time-left) decay puts 80% decayed near 11:50).
- A **fixed (opening-strike) straddle** never reaches the threshold on a big-move day —
  intrinsic value props it up — so it **sidesteps trend/crash days entirely**, at the cost
  of sitting out ~40% of days at $0 (which dilutes per-calendar-day growth).

The decisive comparison: the always-enter-at-14:00 fixed clock (the old "14:00→15:30
STO", once credited with g(½)=0.11) was **also** pure truncation. Honestly marked
(priceable-subset 15:30 trade-out with exit friction) the fixed clock **loses money**
(3×20 ROM −1168%, 1×20 −861%, g(½)=0.00). What the trigger adds over the clock is
**crash avoidance**: entering only after ~60% decay (FRAC ≈ 0.40: the straddle has dropped to 40% of its opening value) skips the high-IV crash days that the
dumb clock walks straight into and eats. **The trigger's edge is day-selection, not the
time window.** The 1×20 structure carries the lowest tail and is the best trigger
structure.

### 4. The friction reversal — mids ranks high-turnover systems backwards

A documented **empirical** finding about *ranking*, not a call to chase friction
precision. Under one consistent fill charge (half the full four-leg cross,
Σ(leg-spreads)/4, at entry and exit), the relative ranking of these systems **inverts**
versus mids:

- The **BTO-straddle flip** (the flip_sim exploration) is the **best system at mids**
  (e.g. 400/400: mids g 4.80, Sharpe 7.59 — beating every trigger config) and **near-last
  under friction**, because its friction cost = fills × size, and it is the worst on both
  ($20k-sized, 0.6–2.3 flips/day, each a close *and* an open). The flip-heavy 800/200 and
  1000/200 configs go **negative** under friction.
- The 1-lot, single-entry **3×20 trigger** is unremarkable at mids and is the *least*
  damaged by friction (one entry, defined legs).

**Lesson: never trust a mids ranking on a high-turnover book.** This is consistent with
`g_half_definition.md` v1 (Section 6): friction is a coarse, non-gating approximation and
mids remains the working basis — the *one* place it earns refinement is exactly this case,
a high-turnover system that mids visibly flatters and where a coarse haircut flips the
ranking. This finding documents that reversal; it is **not** a mandate to pursue per-leg
friction to high precision.

### 5. Active overlays all SUBTRACT

Every active overlay tried on top of the static short subtracts value:

- **Flip / "do the opposite" (flex)** whipsaws: it reverses to long at the move's extreme,
  right before the move reverts, losing on both sides.
- A **flat stop-out** (cut to flat, sit out the rest of the day) is the *only* reactive
  adjustment that helps — and it is risk-reduction, not return-improvement: 3×20 worst day
  −$2,708 → −$1,030, Sharpe 2.05 → 2.35. It is reactive (cut after the smack), never
  predictive.
- **Profit targets and profit-locks** on this short do not add; the clean structural hold
  is the baseline they fail to beat.

The pattern matches the rest of this board: machinery that reacts to the path adds
turnover and friction exposure without adding edge. The honest design is the simple
structural hold plus, at most, a flat stop for tail control.

### 6. Triage of refuted systems — documented and shelved

The following are refuted on this sample and **shelved** (documented here so they are not
re-explored from scratch):

- **flip_sim (BTO-straddle flip):** best at mids, dies under friction (Section 4). Shelved.
- **9-splat:** margin trap, negative post-friction, ruinous on crash days (Section 2).
  Shelved.
- **All active overlays (flip/flex, profit-target, profit-lock):** subtract (Section 5);
  only the flat stop survives as a risk control. Shelved as return enhancers.

The surviving line of work is the **narrow static / single-entry trigger short** (1×20 /
3×20), held structurally, with the trigger's value understood as crash-avoidance day
selection rather than a growth boost over the best static system.

**Tooling (origin scripts, for reproduction):** `scripts/straddle_trigger.py`
(trigger-timed STO splat), `scripts/frac_sweep.py` (FRAC threshold sweep),
`scripts/grid_stats.py` (rank structure × frac × hold), `scripts/flex_trigger.py` (flex /
flat stop-out plus the Σ(leg-spreads)/4 slippage), and the flip-system origin scripts
`scripts/flip_sim.py` / `scripts/flip_sweep.py` / `scripts/flip_slip.py`. A half-Kelly
risk-of-ruin engine (`scripts_local/monte_carlo.py`, from OHP-0048) exists as a tool for
when sizing is revisited later.

## Sizing

- ROM is the wrong objective; optimize **Sharpe/g\*** subject to a survivable **CVaR**.
- `g(½) ≈ 0.74 × g(1)` confirmed empirically (the 2c−c² rule). Half-Kelly ≈ 75% of growth, ~50% of variance.
- **1-splat at half-Kelly ≈ 0.52%/day** on the whole account — lands on the ½% mandate.
- Size to the **drawdown**, not to f\* — for path-dependent / clustered-loss systems (TDIF)
  the max-DD (2.7× margin) is the binding constraint and forces sizing well below quarter-Kelly.
- f\* and g\* are margin- and bankroll-invariant; Sharpe/Sortino are scale-free. Bankroll only
  enters when converting f\* → lot count.

## TDIF (Dale Perryman's laddered 0DTE iron fly) — the external benchmark

- Data: `/home/rob/src/risk_management_tool/data/risk_management_tool-cc-jj.csv` (653 trades, Apr-2023→).
- Decoded from his video + Theta Profits write-up: enters ~11:00 ET, ATM fly, 40–50-wide wings,
  **dynamically ladders** 1–8 flies (adds/removes as price moves), exits at 90–100% of max loss,
  flies into the close ("power hour"). $12.5–20k buying power/contract-day, ~$8k "bad day,"
  rare max-loss days from human error.
- Validations vs our data: $20k margin ✓; our 95% CVaR −$7,706 ≈ his stated $8k bad day ✓;
  −$15,185 worst = his "off-reservation" day ✓.
- **Structural weakness (→ OHP-0044):** TDIF P&L is *path-dependent* — the close-and-reopen churn
  realizes whipsaw losses on choppy days. A static splat is *path-independent* (only the close
  location matters), so it harvests the mean reversion TDIF pays for. Mirror caveat: TDIF's chase
  wins on *trend* days where the static splat trends off its cluster and can't recenter.

## OHP-0044 — TDIF whipsaw vs static-splat path-independence (651 joined days)

**The reframe that mattered: it is not chop-vs-trend, it is does-price-park-and-when.** TDIF is
short gamma with a stop-and-recenter overlay, so it bleeds on REALIZED MOVEMENT either way — a
choppy tape wiggles it through its tolerance, a trend drifts it off the body into a *string* of
near-max-loss chase legs. TDIF P&L ≈ theta harvested at the level the day finally parked, minus the
realized chase losses getting there. So the axis is not the shape of the move but **whether price
parks, and how early** (early = theta still left to harvest). A static open-wait-close splat ignores
the path entirely — only where the close lands relative to a fly body matters.

**Table 1 — TDIF loss-rate climbs monotonically by park bucket (settle band ±0.20%).** The
does-price-park-and-when axis predicts TDIF's losing days cleanly:

| Bucket | settle | n | TDIF loss% | mean $ | total $ |
|---|---|---|---|---|---|
| `parks_early` | ≤14:30 | — | **17.6%** | **+$1,315** | green |
| `parks_too_late` | 14:30–15:30 | — | **52.1%** | +$331 | ~flat |
| `never_parks` | no settle ≤15:30 | — | **83.9%** | **−$2,584** | **≈ −$354k** |

- TDIF wins on move-then-park-early and loses almost 6-in-7 days when the move never parks (chop OR
  trend-to-the-close). The entire never_parks bucket is a **~−$354k** sink — the chase paid for a
  settle that never came.

**Table 2 — the static splat is the HONEST counterfactual, not a clean rescue.** On the same TDIF
bleed days the splat is path-independent (it cannot churn), but it still needs the **close to land
near a body** — it sidesteps the churn, not the directional miss:

| 9x50 splat on TDIF bleed days | win% | mean $ |
|---|---|---|
| `parks_early` | **63%** | **+$913** |
| `parks_too_late` | **29%** | **−$3,993** |

- Where the day parked early (move resolved, close sits on a body) the splat is green-leaning and
  banks what TDIF paid churn to reach. Where the day parked too late / never parked, both lose —
  the splat misses the body for the same reason TDIF could not settle. **Path-independence buys you
  out of the whipsaw, not out of being on the wrong side of the close.**

**Method / params.** `activity` = sum(abs per-minute moves) / max(abs(close−open), floor), reported
with raw path-length and net-move in pts (high = travelled far, went nowhere). `settle` = earliest
minute whose forward excursion holds within a ±0.20% band through the close (sensitivity reported at
±0.10 / 0.15 / 0.25%). `theta-remaining` proxy = minutes from settle to 16:00 (primary, robust),
cross-checked against summed cached ATM theta settle→close (secondary; late-day 0DTE theta too noisy
to be the sole key). Buckets: `parks_early` settle ≤14:30, `parks_too_late` 14:30–15:30,
`never_parks` no settle ≤15:30. The counterfactual **reuses the committed**
`replay_ctr3x20{pt,nopt}` / `replay_aft9x50{pt,nopt}` baselines (nopt = path-independent
hold-to-15:30); no new splat sim. Inner-join on `YYYY-MM-DD` to `replay_tdif.csv` → **651 joined
days** (2023-08-01 → present; the ticket's "Apr-2023" was wrong, TDIF's real record starts
2023-08-01).

**Tooling.** `scripts_local/regime_park.py` (pure activity/settle/bucketize/join/table logic + a thin
duckdb shell) and `scripts_local/run_regime_park.sh`; artifact `analysis/regime_park.csv` (per-day regime
metrics joined to TDIF + both splat P&Ls).

## OHP-0045 — does a big overnight gap make the post-gap move UNDERPRICED? (NEGATIVE, 849 days)

**The reframe tested, and the verdict: NOT supported.** The hypothesis was that a large overnight
gap (prior-session close → today's open) leaves the post-gap intraday MAGNITUDE underpriced, so a
BTO ATM straddle bought at the open (sized to a $20k budget, `N=floor(20000/(premium*100))`) and
held to the 16:00 PM-cash settle should profit — and should profit MORE in the big-gap bucket. On
849 days (2023-01-04 → 2026-05-29) it does not. **The top |gap/premium| quintile mean move/premium
is 1.030 vs 0.995 unconditional — it barely clears the 1.0 breakeven and barely beats the baseline;
top-bucket win-rate is 40.8%, BELOW the 41.5% unconditional. Every bucket's median day P/L is deeply
negative (~ −$3k). The long bleeds the premium on the typical day and is rescued only by a thin
right tail.**

**Table — by |gap/premium| quintile (PRIMARY); the gradient is faint and never a real edge.**

| Bucket | n | mean P/L | median P/L | win% | mean move/prem |
|---|---|---|---|---|---|
| Q0 (smallest gap) | ~170 | **−$1,474** | −$4,719 | 38.2% | **0.920** |
| Q1 | ~170 | +$464 | −$1,749 | 44.1% | 1.023 |
| Q2 | ~170 | +$98 | −$3,171 | 40.6% | 1.001 |
| Q3 | ~170 | +$72 | −$3,196 | 43.5% | 0.999 |
| Q4 (biggest gap) | ~170 | +$460 | −$3,200 | **40.8%** | **1.030** |
| **unconditional** | 849 | −$77 | −$3,101 | **41.5%** | **0.995** |

- **The smallest-gap quintile is the WORST** (mean −$1,474, move/prem 0.920) — the opposite of a
  monotone "bigger gap → bigger relative move" story. There is a faint upward gradient from Q0, but
  it tops out at a marginal 1.030 and never becomes a fundable positive edge.
- **WHY — the make-or-break control bites.** The richer opening premium on big-gap days (IV up)
  roughly cancels the larger realized move, so the post-gap move is NOT meaningfully underpriced at
  the open. The SECONDARY gap-pct-of-prior-close cut tells the same story (Q4 move/prem 1.004 vs Q0
  0.936). Today's live example (move/premium ~2.1×) was a tail event, not the expectation.
- **SCOPE CAVEAT — this refutes "magnitude is underpriced," NOT "gaps fade."** The straddle is
  direction-agnostic, so it cleanly tests whether the post-gap MOVE beats the premium, but says
  nothing about the directional "gaps retrace/fade" claim. That needs a cheaper directional
  instrument and is filed as the follow-up **OHP-0046**.
- **Friction note.** Intrinsic settle (`abs(close−strike)−premium`) is the reliable measure; the
  actual near-16:00 chain is thin/wide, so the secondary mid cross-check costs ~−$25/contract over
  the 27 days with a clean both-leg closing quote. Use intrinsic.
- **Context.** This confirms the **Bizarro long-premium negative-carry pattern** (a naked long
  straddle is a structural loser that needs the tail to pay), and is the **mirror of OHP-0044**:
  the same trend/continuation-to-the-close days that bleed the short splat were supposed to pay this
  long-gap filter — they do not pay enough to overcome the premium.

**Tooling / method.** `scripts_local/gap_straddle.py` (pure gap/normalize/sizing/bucketize/median/
direction/table logic + a thin duckdb shell) and `scripts_local/run_gap_straddle.sh`; artifact
`analysis/gap_straddle.csv` (849 rows). Method = |gap/premium| quintiles on the full warm cache
(no START_DATE gate, first session dropped for want of a prior close), a load-bearing `bid>0 AND
ask>0` both-leg premium filter (no synthesis — drop the day), sizing `N=floor(20000/(premium*100))`,
and prior session = the previous EXISTING dir (holiday-robust).

## OHP-0046 — do large overnight gaps FADE intraday, and can a cheap directional bet capture it? (WEAK / FRAGILE, 849 days)

**The directional follow-up to the OHP-0045 magnitude null, and the verdict: a fade is REAL but
WEAK and ONE-SIDED, and the defined-risk vertical does NOT convert it into a robust, tail-survivable
edge.** OHP-0045 refuted that post-gap *magnitude* is underpriced (the direction-agnostic straddle
pays for the tail it does not need). This ticket tests the claim the straddle could not: does a large
SIGNED overnight gap (open − prior close) predict a SIGNED intraday FADE (close leaning back toward
the prior close), and can a cheap DEFINED-RISK directional debit vertical monetize it without being
ruined by the gap-and-go continuation tail (the OHP-0044 never-park / trend days)? Two steps: STEP 1
measures the underlying-only signal (zero premium drag); STEP 2 monetizes it.

**STEP 1 — SIGNAL (underlying only).** Regress the SIGNED normalized intraday move (`move/premium`)
on the SIGNED normalized gap (`gap/premium`). A reliable fade is a NEGATIVE slope AND a NEGATIVE r AND
a clearly POSITIVE mean fade component (`fade_move = −sign(gap)·move`, positive = faded toward prior
close). **The signal technically clears that gate but is economically tiny: unconditional slope
−0.0458, Pearson r −0.0325 (n 849), mean fade/prem +0.0678, fade hit-rate 53.1% (451 fade / 398
continue / 0 flat).** An r of ≈ −0.03 explains essentially nothing of the variance.

| Signed gap/prem quintile | n | slope | r | fade hit% | reads as |
|---|---|---|---|---|---|
| **Q1** (large gap-DOWN, fades UP) | ~170 | **−1.05** | **−0.135** | **63.5%** | the only real fade |
| … | | | | | weak/mixed |
| **Q4** (largest gap-UP) | ~170 | ≈ 0 | ≈ 0 | **42.6%** | **CONTINUES, not fades** |
| **unconditional** | 849 | **−0.0458** | **−0.0325** | **53.1%** | weak, one-sided |

- **The fade is one-sided.** It lives almost entirely in the gap-DOWN tail (Q1: slope −1.05, r −0.135,
  hit 63.5% — gap down, drift back up). The biggest gap-UP bucket (Q4) does the OPPOSITE: it CONTINUES
  (hit 42.6%, slope/r ≈ 0). A strategy that always fades both directions is averaging a genuine
  gap-down fade against a gap-up continuation — exactly why the unconditional r collapses to −0.03.

**STEP 2 — MONETIZE (defined-risk debit vertical, WIDTH 25pt).** Fade direction, entered at the open,
held to the 16:00 PM-cash intrinsic settle, sized to $20k (`N=floor(20000/(net_debit·100))`): gap UP
fades DOWN via a bear put spread (long ATM, short ATM−25, snapped to the listed grid); gap DOWN fades
UP via a bull call spread (long ATM, short ATM+25). Both legs from the `bid>0 AND ask>0` no-synthesis
map; non-positive net debit drops the day.

| | mean P/L | median P/L | win% | shape |
|---|---|---|---|---|
| **OHP-0046 vertical (uncond)** | **+$1,360** | **−$14,742** | **40.4%** | sharply left-skewed |
| OHP-0045 straddle (uncond) | −$77 | −$3,101 | 41.5% | left-skewed |

- **A positive mean masking a deeply negative median — NOT a clean edge.** The +$1,360 mean is carried
  by a thin right tail of big fade days; the typical day loses, and loses big (median −$14,742, most
  of the debit). Only Q1–Q3 post positive means; Q0 and Q4 are negative. Versus the OHP-0045 straddle
  the vertical's mean is higher (+$1,360 vs −$77) but its MEDIAN is far worse (−$14,742 vs −$3,101) and
  its win-rate lower (40.4% vs 41.5%) — the tighter cap and the cheaper instrument mean MORE total-loss
  days, not fewer. The directional bet did not rescue what the straddle could not earn.

**TAIL — the defined-risk cap HOLDS exactly.** A debit vertical's worst per-day loss is mathematically
`−net_debit·N·100`. Across all 849 days the **realized worst day = −$20,000 = the capped floor,
breach = False** — the cap held precisely on the runaway gap-and-go days that would ruin an uncapped
delta-one fade (e.g. 2025-04-04, gap −128 / intraday move −194: the gap-down "fade" continued straight
down ~322pt total, and the bull call spread lost only its capped debit, not the whole move). This is
the one unambiguous win: defined-risk survivability is confirmed.

**VERDICT.** A weak, fragile, one-sided directional fade IS detectable (it is the gap-DOWN bucket
retracing), but the defined-risk vertical does NOT turn it into a robust, tail-survivable positive
edge — a positive mean sitting on a deeply negative median and a sub-coin-flip win-rate. Like OHP-0045,
this is the **Bizarro long-premium negative-carry pattern**: the long debit structure bleeds on the
typical day and needs the tail to pay, and here the tail does not pay enough. The cap holds, the edge
does not. (Open residual: a gap-DOWN-only fade, sized far smaller, is the only fragment worth a future
look — folds into a possible OHP-0046 follow-up.)

**Tooling / method.** `scripts_local/gap_fade.py` (pure fade/sign/regression/pricing/sizing/bucketize/median/
direction/table logic + a thin duckdb shell) and `scripts_local/run_gap_fade.sh`; artifact
`analysis/gap_fade.csv` (849 rows, span 2023-01-04..2026-05-29, 3 dropped). Step-1 OLS slope and Pearson
r are hand-rolled (no numpy; zero-variance and too-few-points guarded). PRIMARY buckets are SIGNED
gap/premium quintiles (so gap-up and gap-down stay separate), with SECONDARY gap-pct and TERTIARY
abs(gap/premium) cuts for OHP-0045 continuity. Same warm-cache discipline as OHP-0045: full cache, first
session dropped, load-bearing `bid>0 AND ask>0` both-leg filter (no synthesis — drop the day), holiday-
robust prior session = previous EXISTING dir, intrinsic PM-cash settle.

## Methodology / reproducible scripts (in `scripts/`)

- `sto_splat_gen_sweep.sh` — generic splat sweep (month, entry, exit, count, spacing, width) → per-day credit/pnl/mfe/mae + ROM summary.
- `full_stats.sh` — stats engine: reads `pnl [credit]` from stdin → edge/acc/PF/Sharpe/Sortino/f\*/g(1)/g(.5)/CVaR/maxDD/ROM.
- `run_master_table.sh` — master scoreboard across all systems.
- `run_window_grid.sh` — count family × 5 windows (the timing grid above).
- `run_count_risk.sh` — count family risk metrics for one window.
- `kelly_var.sh`, `ratios.sh`, `metrics_full.sh` — single-series Kelly/VaR/CVaR/Sharpe/Sortino.
- `splat_catstop_sweep.sh`, `splat_exit_sim.sh` — floor/trail/stop exit experiments (on the wide 9-splat).
- `fetch_backfill.sh` — the Jan-2023→present 0DTE backfill (FRED key for gamma).
- `sim_3straddle.py` — intraday re-splat sim (N-straddle): straddle-spaced, re-centered, hysteresis; exit modes none/pt200/trail; args (exit, N, up_buffer, entry, exit_mode).
- `run_3straddle.sh` — wrapper → one full_stats line for a re-splat config.
- `run_statistics_org.sh` + `append_adaptive_org.sh` — regenerate `statistics.org` (static sweeps, then the adaptive section).

## Fast-move quote dislocations — read the tape, not the screen (5/18, tick data)

The lovin_it/MEIC fast-move question — "what do we do when the market moves fast?" — got
its test case on **2026-05-18 ~15:01–15:02** (a violent SPX bounce). At 1-minute resolution a
7460 call (68 pts OTM, ~$0.05 value) spiked the max-extrinsic line; the quote screen showed
bid ~$17 / ask ~$160. First read: *"phantom quotes, makers pulled back, nothing traded there."*
**The tick tape refutes that** (`scripts/diag_trades.py` → ThetaData v3 `/option/history/trade`).

- **The dislocation was REAL, not phantom.** In 15:01–15:02: **2,407 contracts, 795 prints, 345
  at ≥$5**, ramping tick-by-tick $5 → $70.14 (15:01:59) → **$85.00** (15:02:11), then back to
  $0.58 by the 15:03 close and ~$0.20 by 15:04. OHLC agrees (15:01 H $70.14, 15:02 H $85.00).
  Real fills on a call worth pennies on both sides of those 90 seconds.
- **Both were true at once.** The *quoted* ask was a phantom ~$160 (bid $9–18, spread $140–151 —
  a genuine maker pull-back), AND real trades cleared *inside* that blown spread at $17–85.
  "Quotes lied and nothing happened" was half-wrong; the bat was real.
- **Implication for short-premium stops.** A quote/last-price stop firing into that minute takes a
  *real* catastrophic fill ($17–85) on what settled a ~$0.20 non-event; holding with no stop
  survived but ate a ~2-min mark of **−$1,700 to −$8,500/contract**. The robust answer is an
  **underlying-gated stop**: SPX sat ~7392 (68 below the strike), so nothing justified an $85 call
  — the option market detached from the index, and the index is the honest reference.
- **Tooling/tier.** `scripts/diag_trades.py` probes v3 `ohlc`/`trade`/`quote` for one contract
  around a window. Historical tick **trade** (ms) and 1-sec **quote** are confirmed on our
  **Standard** tier (no Pro gate, 2026-06-04). Request to wire them into mdfetch: `docs/r.org`.

## Open questions

1. **More data.** All above is 65 days, one regime. The backfill (~800 days, multiple regimes) is the #1 priority to move from "indicative" to "real."
0. **Friction haircut (make-or-break for the re-splat systems).** The adaptive straddles' gaudy ratios are mids-only; re-splat turnover is huge. Charge realistic per-leg commission + slippage on every fill and see what survives. Strong prior: the low-turnover static afternoon structures survive; the re-splatters may not.
2. **Isolate entry vs exit** in the afternoon edge (14:00→close and 10:00→15:30).
3. **Within-window optimization:** exact start/end minute, wing width vs Kelly fraction frontier (growth vs tail).
4. **OHP-0044 — SUBSTANTIALLY ANSWERED** (see the OHP-0044 section above, 651 joined days). The
   weakness is real but the axis was *does-price-park-and-when*, not chop-vs-trend: TDIF loss-rate
   17.6% / 52.1% / 83.9% across parks_early / parks_too_late / never_parks (never_parks ≈ −$354k).
   The static splat is path-independent so it dodges the churn, but it is NOT a uniform rescue — it
   still needs the close near a body (9x50: 63% win parks_early, 29% parks_too_late). Open residual:
   a forward-usable park/settle *forecast* (the hard part) — folds into the OHP-0044(5) regime filter.
5. **Regime filter:** static-on-chop / chase-on-trend hybrid — does it beat either pure approach?
7. **OHP-0045 — ANSWERED, NEGATIVE** (see the OHP-0045 section above, 849 days). A big overnight gap
   does NOT make the post-gap intraday MAGNITUDE underpriced: top |gap/premium| quintile move/prem
   1.030 ≈ unconditional 0.995, win-rate 40.8% below the 41.5% baseline, every-bucket median P/L
   deeply negative — the richer big-gap premium cancels the larger move. Open residual: this is
   direction-agnostic, so the directional "gaps fade/retrace" claim is untested and folds into
   **OHP-0046** (a cheaper directional instrument).
8. **OHP-0046 — ANSWERED, WEAK / FRAGILE** (see the OHP-0046 section above, 849 days). A large signed
   overnight gap predicts only a WEAK, ONE-SIDED intraday fade (uncond slope −0.046, r −0.033; the
   fade lives in the gap-DOWN tail at Q1 hit 63.5%, while the biggest gap-UP bucket Q4 CONTINUES at
   42.6%). The defined-risk debit vertical does not monetize it cleanly: positive mean +$1,360 but
   median −$14,742, win 40.4% — worse median than the OHP-0045 straddle. The one clean result is
   tail-survivability (realized worst day = capped floor −$20,000, no breach). Open residual: a
   gap-DOWN-only fade sized far smaller is the only fragment worth a follow-up.
6. **Sub-minute underlying.** The 5/18 $85 print happened while our 1-min SPX read ~7392 — can't
   tell if SPX flashed toward 7460+ sub-minute (partly intrinsic) or stayed put (pure panic
   extrinsic). Needs the SPX index path at tick resolution (filed in `docs/r.org`).
