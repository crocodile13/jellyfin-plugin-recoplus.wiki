*English · [Français](Rangees-d-accueil-fr) · [Home](Home)*

# Home rows

With the [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) plugin (HSS), Reco+ fills several home rows. Which rows to show, in which order and for which accounts is set in HSS; Reco+ decides their **content**.

## 1. The rows, in filling order

| Row | What it looks for |
|---|---|
| **For you** | the top of the account's ranking: pinned titles, then its best titles |
| **Trending**, **Popular**, **Upcoming** (with Seerr) | TMDb's current lists, ordered by an adjustable blend of TMDb's order and the account's taste (see below) |
| **New for you** | recent arrivals **that** rank in the account's top quarter by taste: a quiet month does not fill it with anything |
| **Because you liked X** (1 to 3) | around a title the account watched and liked (most liked and recent first, never two from the same saga): the titles that resemble it most. Fewer than 6 close titles: the row is empty |
| **Movies for you**, **Series for you** | the rest of the ranking, split by default (merged: "More for you") |

**Never a title in two rows**: each row takes its titles in the order of this table, and only among the rows HSS shows to the account. Every row has the same size (20 titles by default). Advanced option (off by default): let a title come back in another row when it is among that row's best for its question.

## 2. Movies, series, or both

Each row can show movies and series, movies only, series only, or be **split into two rows** (each with its title). On Save, Reco+ updates each account's HSS home screen: where the row was shown, its two halves take its place (and the other way round when merged back).

## 3. Current lists (with Seerr)

At each full computation, Reco+ reads TMDb's trending (this week or today), popular and upcoming lists, movies and series (40 of each, cached 6 hours).

- Each account only sees what it has not watched.
- Order: `0` = TMDb's order, `1` = the account's taste alone, a blend in between ("share of taste in the order").
- Outside the library, only what matters and suits the account: minimum TMDb popularity and votes, and a **minimum taste** (the title must rank, for this account, at least as well as an adjustable share of its library). "Upcoming": the most anticipated.
- The trend also enters the **popularity bonus** of every row (see [The score](The-score)).

## 4. Content of each row

Each row can show the library only, titles outside the library only (Seerr), or both mixed. See [Extended mode](Extended-mode) for how outside titles are found and placed. The server composes each row; the home-screen script applies that composition, and the row keeps its size.

## 5. Why this title

On the page of a title opened **from a Reco+ row**, a discreet grey line says why it was proposed:

- "Because you liked X" — X is always a watched title (movie seen or half watched, at least one episode), never a mere favourite or request; shown only when the two titles clearly resemble each other (cosine ≥ 0.12, measured on real TMDb metadata);
- "Sequel to X", "New episodes", "Trending this week", "Recently added".

Nothing on the home cards, nothing when the title is opened from elsewhere. **No reason rather than a vague or wrong one.**

## 6. Without Home Screen Sections

The rows do not exist; Reco+ still replaces Jellyfin's suggestions, "More like this" and the movies Suggestions tab. Titles outside the library then get their own row, below the first one of the home screen.

## 7. TV apps

Titles outside the library only exist in the web client (they are added by the script). TV apps see the rows with library titles only.

→ Next: [Extended mode](Extended-mode)
