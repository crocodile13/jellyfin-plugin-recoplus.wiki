*English · [Français](Calibrage-et-mesures-fr) · [Home](Home)*

# Calibration and measurements

## 1. The measure: replaying the history

The whole question is: **when an account started a new title, at which rank was that title in the list computed just before**, using only what was known at that moment?

- **Nothing from the future**: each case only sees what existed then (a title started before but finished after is "in progress"; a request counts from its date).
- A title requested or watchlisted before being watched **is not a case**: the account found it on its own.
- **Rank gain** `1 / log2(1 + rank)` over **all** candidates, rather than "in the top 10 or not": far more statistical power from the same history.
- **Cases**: every title started (known date, bulk marks excluded) once the account had adopted at least 2; a title started but not adopted counts half. Each case weighs by the history already known (`n / (n + 3)`), and accounts are balanced (`1/√cases`): a heavy viewer does not decide alone.

## 2. Calibration (Calibration tab)

It looks for engine settings that would do better on **your** history. Nothing is applied without your click; the previous settings are kept for rollback.

| Method | Principle | History needed |
|---|---|---|
| **Learned choice model** (default) | in each case the account picked one title among all it could have been offered: the 10 score weights that make these choices most likely are learned in one go (conditional logit), staying close to the current settings without evidence | ~10 cases per weight; about a minute |
| **Coordinate search** | one setting at a time, over 30+ settings (content and signals included): a 5-point grid then refinement; a change is kept only if it improves the whole **and** loses on neither half of the accounts | ~20 cases per setting; up to an hour |
| **Neural network** (experimental) | a small non-linear correction (10 → 8 → 1, 96 parameters) added to the score, pulled back to zero without evidence | ~10 cases per parameter |
| **Automatic** | all of them, keeping the one that generalises best | long |

### Not fooling ourselves

- **Cross-validation by account**: each method is redone without one group of accounts and measured on that group, for every group (√accounts groups, between 2 and 10).
- **How far to move**: each method yields a path away from the current settings; the shortest point that does almost as well as the best is kept (one-standard-error rule): without clear evidence, move less.
- **Honest gain**: since the point on the path and the method are chosen on those same measurements, the winner's gain would be flattering (the best of several noisy draws). So the whole choice is made again without each group of accounts and judged on it.
- **Recommended** only if that gain is sure (95 % confidence interval, bootstrapped by account, above zero) and at least **1 %**.
- Fewer than **50** usable cases: nothing is proposed.

## 3. What was measured

**On a real server** (126 cases over 11 accounts) — adopted title in the top 10:

| Method | Top 10 |
|---|---|
| Random (Jellyfin's `/Items/Suggestions`) | 2 % |
| Jellyfin 12 recommendations (faithful replica) | 11 % |
| **Reco+ (default settings)** | **18–19 %** |

The 95 % confidence interval of the gain goes from 0 to +13 points: Reco+ is not worse, but with so little history the size of the gain is uncertain. A variant without the guard rail scored 32 %, only by recommending new arrivals to everyone: rejected.

**Measured design choices** (calibration, cross-validation): personalised diversity +0.8 % (became the default); weighting series by watch time equal to counting episodes; time of day −0.7 to −3.8 % (off); current taste no effect (off); **plot summaries** as extra content (words of each TMDb overview, measured on the bench at several weights): no gain — held-out titles found in the top 10 went from 25.8 % to 24.2 % at a small weight and 18.2 % at a large one, the TMDb keywords already say what the summary says, so it was dropped; coordinate search: +16 % on the history used to tune it, but **worse** on unseen accounts — the overfitting that cross-validation makes visible.

**Integration bench** (CI): a real Jellyfin (the newest supported version, 12.4 today) with ~380 real titles in 14 universes (Ghibli, crime, horror…), 30 simulated accounts with held-out titles, and a real Seerr. Every engine change is compared on this bench before release: held-out titles found, share of the rows within the account's tastes, relevance of each row read by hand. Measurement of 1.4.0 (1 December 2026, simulated accounts): **36 %** of the held-out titles are found in the top 20 (8 % by simply proposing what the household watches), **23 %** in the top 10 (2 %); calibration recommends +5.7 % there (95 % confidence interval: 3.8 to 7.9 %); first full computation: 258 s, 511 MiB of memory.

## 4. The effect on your server (State tab)

Every computation notes, per account, the library titles offered in its rows (row and position the first time). The history then tells what happened: share **started within 7 days**, **finished within 30 days**, by row and by position, and the share of titles started in the last 30 days that had been offered shortly before. Nothing is asked of the accounts.

→ Next: [Computation and robustness](Computation-and-robustness)
