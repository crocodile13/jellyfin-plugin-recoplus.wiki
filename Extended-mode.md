*English · [Français](Mode-etendu-fr) · [Home](Home)*

# Extended mode: titles outside the library

Optional, with Seerr. Reco+ also proposes titles **missing from the library**, found in the TMDb catalogue from what each account likes, then ranked by **the same engine and the same guard rail** as the library. Nothing is ever requested automatically.

## 1. Where candidates come from

Each source can be switched off (Extended mode tab). "Liked titles" are the account's **30** most liked.

| Source | What it reads |
|---|---|
| **Close to liked titles** | TMDb recommendations and similar titles of each liked title (2 pages each) |
| **Missing saga parts** | the other movies of sagas with a liked title, in release order |
| **Its authors** | the filmography of directors, creators and writers present in at least **2 liked works** (a saga counts as one); only what shares **two genres** with those works |
| **Top rated** | all genres (at least 1,000 votes) |
| **Its favourite genres** | the top rated of the 5 genres that weigh most |
| **Its themes** | the 10 TMDb keywords present in at least 2 liked works; never a production keyword ("based on novel or book", "after-credits scene", "sequel", "remake"…) |
| **Its studios and networks** | present in at least 3 liked works |
| **Its original languages** | weighing at least 15 % of the liked titles |
| **Crossings of its tastes** | genre × theme, genre × original language: more precise than a single lead |
| **Little-known gems** | very well rated (≥ 7.8) but few votes (50 to 500), all genres and favourite genres |

Discovery lists are read at page 1, then at **pages drawn at random each day** (specific to the account): every day, other titles.

## 2. Merging and filters

- **Balanced merge**: each round, every source gives as many titles as its weight, without duplicates, up to the budget of **200** detailed titles per account. No source can take every slot.
- **Left out**: already in the library, already requested or watchlisted, watched, hidden, not released yet, forbidden by parental control (known certification not above the account's limit: stricter than Jellyfin), fewer than **50** TMDb votes (every source), movie shorter than **40 minutes**, **re-edit** of existing films.
- Exploration (genres, themes, studios, languages, top rated): TMDb rating at least **7.5** and at least **500 votes**.

## 3. Ranking

Kept candidates get content vectors like library titles, then are scored by the **same score** (taste, guard rail, bonuses — TMDb agreement counts too) and ranked with the same rules (diversity, sagas: a part only once the earlier ones are seen). An adjustable **daily randomness** (0.3) lets titles of similar value swap places; a clearly worse title never overtakes a very good one. **40 titles** are kept per account.

## 4. Discovery boldness

A slider from cautious to bold sets in one move the exploration's minimum votes and rating, the genres explored for gems and the daily randomness. The middle (balanced) matches the defaults. Measured with a real Seerr: bold divides the median votes of the proposed titles by 2 to 7, with the same average rating and fit with the account's tastes.

## 5. Placement in the rows

An outside title goes into **one** row only, the top one first, depending on what each row looks for; the library titles it replaces move down to the next rows, and every row keeps its size.

In a "mix" row:

- **Fixed interval** (default): one outside title every **3 cards**;
- **Free**: library and outside titles scored together on what they have in common (taste, rating, recent release — not "watched together" nor household popularity, which only library titles can have), optionally with a minimum per row and **discovery slots** for the best rated.

## 6. Display

With Jellyfin Enhanced linked to Seerr: its cards, details page and **Request** button, with the live Seerr status (Reco+ asks Jellyfin Enhanced to load its Seerr module on the home screen). Otherwise: Reco+'s own cards, which open the Seerr page, and its own Request button. Requests are always made **on behalf of the account**, with its Seerr permissions and quotas.

## 7. Cost

Exploration is the long part of a computation (Seerr calls rate-limited so as not to overload it; lists and details cached). On a full computation it only runs again for accounts active in the last 30 days (a play or just signing in), and at least once a week for the others. Measured order of magnitude: 30 accounts in ~8 s with a warm cache; the first computation, cold cache, depends on the network (2 to 3 minutes).

→ Next: [Calibration and measurements](Calibration-and-measurements)
