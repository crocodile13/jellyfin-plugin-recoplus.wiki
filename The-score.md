*English · [Français](Le-score-fr) · [Home](Home)*

# The score

Every title the account has not seen (a **candidate**) gets a score, in two steps: **taste** alone decides the order, then **bonuses** break ties, but only among titles already within the tastes.

## 1. Taste

```
taste = 1.0 × overall tastes
      + 2.0 × closest liked title
      + 0.3 × watched together
      − 0.6 × similarity to abandons
      + 0.1 × title origin
      (+ current taste, + time of day: off by default)
```

**Title origin** (language and country of production): how familiar the account is with them — the share of its liked titles from that origin, plus at first 2 virtual titles in the language and from the country of the account (see the country in [Home rows](Home-rows)). Each title takes its most familiar origin, compared with the average of the candidates: a French comedy rises a little for a French account, a drama from a country it never watches drops a little, and an account that loves Korean series keeps them in front. International mode: no country favoured, only what the account watches. I chose to switch it on with a cautious weight: on the test bench (simulated accounts, all French), 0.3 lowered the share of tastes in the top 10, 0.1 keeps it and serves the francophile account much better. Not yet measured on real histories.

The ingredients are described in [Similarity between titles](Similarity-between-titles). The closest liked title has the strongest weight (2.0): extending a specific taste works better than matching an average.

## 2. Guard rail

Candidates are ranked by taste. Only the **top 60** can receive bonuses, with a share that decreases with rank:

`bonus share = max(0, 1 − rank / 60)` — 1 for the first, ½ for the 30th, 0 from the 60th.

Without this rule, new arrivals were pushed to everyone (for example fan-service anime to a Ghibli-only account). The guard rail cannot be switched off.

## 3. Reserved bonuses

For a candidate of taste `g > 0` and bonus share `p`:

```
score = taste + g × p × (bonus)
bonus = 2.0 × freshness + 0.5 × popularity + 0.1 × rating
      + 0.5 × TMDb agreement + 0.3 × household reviews (+ recent release: off)
```

Bonuses are **multiplicative**: they enlarge an existing taste, they do not create one.

| Ingredient | Computation |
|---|---|
| **Freshness** | `e^(−days since added / 45)`; weight capped at 4 |
| **Popularity** | in the household: `ln(1 + accounts that watched it) / ln(1 + max)`; with TMDb's current trend: `1 − (1 − household) × (1 − 0.5 × intensity)`, intensity `1/√(1 + place in the list)` |
| **Rating** | community rating pulled towards 6.5 when it rests on few votes (Bayesian average, 150 virtual votes: 9/10 on 12 votes ≈ 6.7, on 20,000 = 9), then `(rating − 6.5) / 2` bounded to −1…1; adjustable source (community, critics, best, mean) |
| **TMDb agreement** (with Seerr) | does TMDb recommend this title from several of the account's liked titles? Each mention weighs how much the source title is liked and fades with its position (`1/√(1 + position)`); a title recommended from everything is damped like a too-frequent word |
| **Household reviews** | Jellyfin Enhanced reviews of the **other** accounts, mixed with 2 virtual neutral reviews: one 5-star review weighs little, five matching ones a lot |
| **Recent release** | `e^(−days since release / 365)`; off by default (not evaluated) |

## 4. Shown without being opened

A title that stayed several days on the account's screen without being opened is a discreet "no":

`loss = 0.4 × (1 − e^(−days shown / 7)) × ½^(days since last shown / 30)`

It loses at most 40 % of its score, gradually, then recovers it over time. Opening it resets the counter.

## 5. Requested titles

A title requested in Seerr (or watchlisted) and never watched:

- is scored **without its own request** (otherwise it would perfectly resemble itself);
- is shown in **no row** for one half-life (21 days) after the request: the account already knows it wants it. Once it **arrives in the library**, it goes to the top for a few days (see [From score to list](From-score-to-list)), then is ranked like any other title;
- then comes back gradually: its score is multiplied by `1 − ½^(age / 21 days)`. An old forgotten request that fits the tastes may resurface.

## 6. New accounts

With no known taste, every title would score the same. A **prior** is added: what the household watches, then the community rating. Its weight fades continuously with the account's taste (half at about two liked titles, negligible after).

## 7. Learned correction (optional)

If a "neural network" calibration was applied, a small non-linear correction (96 parameters) learned on these same ingredients is added to the score. Nothing by default. See [Calibration and measurements](Calibration-and-measurements).

→ Next: [From score to list](From-score-to-list)
