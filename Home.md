*English · [Français](Accueil-fr)*

# Reco+: how the recommendations work

This wiki explains **exactly** how Reco+ chooses what to propose to each account, from reading the history to the cards on the home screen. It describes version 1.1.1; the values quoted are the defaults (almost all adjustable, Engine or Extended mode tab).

To install and configure the plugin, see the [README](https://github.com/crocodile13/jellyfin-plugin-recoplus/blob/main/README.md).

## In one sentence

For each account, Reco+ turns everything the account did (watched, abandoned, liked, rated, requested, hid) into a time-weighted **taste**, scores every title it has not seen by its **similarity** to that taste, grants **bonuses** (freshness, popularity, rating…) only to titles already within its tastes, then builds its **home rows** without duplicates, optionally with titles missing from the library found through Seerr.

## The whole path

```mermaid
flowchart TD
    A["Jellyfin history<br/>favourites, ratings"] --> S["Signal of each title<br/>liked / neutral / abandoned"]
    B["Jellyfin Enhanced<br/>reviews, hidden titles"] --> S
    C["Seerr<br/>requests, watchlists"] --> S
    S --> G["Account taste<br/>profile + liked titles"]
    M["Metadata<br/>genres, keywords, people…"] --> V["Content vectors"]
    V --> SC
    G --> SC["Score of each candidate<br/>taste, then reserved bonuses"]
    H["What the household watches"] --> SC
    T["TMDb via Seerr<br/>agreement, trends, votes"] --> SC
    SC --> R["Ranking<br/>diversity, sagas, pinned titles"]
    R --> RW["Home rows<br/>no duplicates"]
    X["Extended mode: Seerr exploration"] --> RW
    RW --> UI["Home screen, Suggestions,<br/>More like this"]
```

## Pages

1. [What Reco+ reads](What-Reco-reads) — sources: history, favourites, ratings, reviews, hidden titles, requests, TMDb, displays.
2. [From viewing to taste](From-viewing-to-taste) — how each title becomes a positive or negative signal, and how it ages.
3. [Similarity between titles](Similarity-between-titles) — content vectors and "watched together".
4. [The score](The-score) — ingredients, formula, guard rail.
5. [From score to list](From-score-to-list) — diversity, sagas, pinned titles, filters, daily randomness.
6. [Home rows](Home-rows) — "For you", current lists, "Because you liked …", new arrivals, the rest; reasons shown.
7. [Extended mode](Extended-mode) — titles outside the library: exploration, filters, ranking, placement.
8. [Calibration and measurements](Calibration-and-measurements) — automatic tuning on the history, and what was measured.
9. [Computation and robustness](Computation-and-robustness) — when and how everything is computed, compatibility guard, security.
10. [Settings](Settings) — every tab of the settings page and the settings levels.

## Design principles

- **Taste decides, bonuses break ties.** A title unrelated to the account is never pushed, however new or popular ([The score](The-score)).
- **Nothing is added without a measurement.** Every idea is evaluated by replaying the history with cross-validation by account; without a proven gain it stays off ([Calibration and measurements](Calibration-and-measurements)).
- **Deterministic.** Same data, same lists; only the adjustable "daily randomness" changes from day to day.
- **Precomputed.** Lists are computed in the background: no Jellyfin page waits for Reco+.
- **Careful with the outside.** Seerr, TMDb and other plugins are optional; a part that no longer fits Jellyfin switches itself off.
