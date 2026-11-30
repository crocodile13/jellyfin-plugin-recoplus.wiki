*English · [Français](Rangees-d-accueil-fr) · [Home](Home)*

# Home rows

With the [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) plugin (HSS), Reco+ fills several home rows. Which rows to show, in which order and for which accounts is set in HSS; Reco+ decides their **content**.

## 1. The rows, in filling order

| Row | What it looks for |
|---|---|
| **For you** | the top of the account's ranking: pinned titles, then its best titles |
| **Trending**, **Most popular of all time**, **New releases**, **Upcoming** (with Seerr) | TMDb's current lists, ordered by an adjustable blend of TMDb's order and the account's taste (see below) |
| **New for you** | recent arrivals **that** rank in the account's top quarter by taste: a quiet month does not fill it with anything |
| **Because you liked X** (1 to 3) | around a title the account watched and liked (most liked and recent first, never two from the same saga): the titles that resemble it most. Fewer than 6 close titles: the row is empty |
| **Movies for you**, **Series for you** | the rest of the ranking, split by default (merged: "More for you") |

**Never a title in two rows**: each row takes its titles in the order of this table, and only among the rows HSS shows to the account. Every row has the same size (20 titles by default). Advanced option (off by default): let a title come back in another row when it is among that row's best for its question.

**Turning a row off** (checkbox at the start of its line, Home tab): it no longer exists. It is neither computed nor read from TMDb (except trending when it counts in popularity), its titles go to the following rows, and it leaves HSS's list at the next Jellyfin restart (until then it is empty, so hidden). Its settings, in Reco+ and in HSS, are kept for its return. “For you” can be turned off too: hidden or off, it no longer reserves its titles, and the ranking continuation starts at the account's first title. Its pinned titles (new episodes, next part of a saga, a request that just arrived) then go to the top of the following rows, within their filters.

**Suggestions and banners** (Media Bar Enhanced…): they read the section chosen in the General tab (by default “For you” for suggestions, the “Because you liked” categories for the movies' Suggestions tab), or Jellyfin. That section is computed for them alone, as if it were the only row, even when off on the home screen: library titles only. On top: with “For you” and the “Because you liked” categories, new episodes, the next part of a saga and a request that just arrived, as on the home screen; with another section, only a request that just arrived (a new episode does not get past the filters of a section that did not pick it).

## 2. Custom sections and priority order

**Add a section** (Home tab): a section entirely to your liking, which joins the HSS rows like the others (ticked once in its table and for the accounts that have their own choice; deleted, it leaves it). The rows above are preset versions of it.

- **Where its titles come from**: the account's ranking (all its possible titles, from most to least to its taste), the library's new arrivals (added within N days), or a current list (with Seerr).
- **Movies, series, both, or two rows**; **content**: library, outside the library (same filters), or mixed.
- **Filters**: genres (at least one), excluded genres, Jellyfin libraries, years, minimum audience rating, production countries, original language, studios or networks, people, tags or keywords. Your library's values are offered.
- **Order**: the account's taste, recently added or released, best rated, or daily shuffle; its own **size** or the rows' size.

**Priority order**: when a title would suit several sections, the first one in the list takes it, the following ones choose among what is left. By default, the order above, your sections just before the ranking continuation. The display order stays HSS's.

Suggestions and movie recommendations (General tab) can read a custom section like a preset row.

## 3. Movies, series, or both

Each row can show movies and series, movies only, series only, or be **split into two rows** (each with its title). On Save, Reco+ updates each account's HSS home screen: where the row was shown, its two halves take its place (and the other way round when merged back).

## 4. Current lists (with Seerr)

At each full computation, Reco+ reads TMDb's trending (this week or today), the most voted titles of all time, new releases and upcoming lists, movies and series (40 of each, more with renewal, cached 6 hours). Trending follows the moment; "Most popular of all time" brings safe bets the account has not watched yet. Every original language is read (an earlier version only read titles in the server's language).

- Each account only sees what it has not watched.
- Order: `0` = TMDb's order, `1` = the account's taste alone, a blend in between ("share of taste in the order").
- **Renewal every day** (0 to 1, per list; 0.6 for the most popular of all time, 0.3 for the others): each day a new draw among the titles read, the best placed coming out most often and those further down now and then; the same list all day long (the draw depends on the day, the account and the row). 0 = fixed order.
- A title already watched never appears, unless the option "also offer a title watched a very long time ago" is on (off by default; 3 years): watched to the end, never abandoned or hidden.
- Outside the library, only what matters and suits the account: minimum TMDb votes and rating (Trending: 300 votes and 6/10; Most popular of all time: 1,000 votes and 6.5/10), and a **minimum taste** (the title must rank, for this account, at least as well as an adjustable share of its library). These values come from a survey of 2,800 titles of TMDb's lists: a title with a few dozen votes is almost unknown. A **series** only needs a quarter of the votes (TMDb counts about four times fewer votes for series). "Upcoming": not released yet, so neither votes nor rating: the most anticipated (TMDb popularity) and the account's taste.
- The trend also enters the **popularity bonus** of every row (see [The score](The-score)).

**New releases** leans little on the account's taste (30 % by default): it shows what has just come out **in the account's country** (60 days by default), in theaters, digital or TV, movies and series, from the library and from TMDb. A title out in the United States but not yet in France is not "new" for a French account.

- **Country of each account**: chosen by me (administrator) for everyone, or by each account on its Reco+ page (Plugin Pages), or detected automatically from the browser time zone, the browser and Jellyfin interface languages, the usual subtitle languages, and a little from the audio languages (many people watch in the original version) and the server's language. Nothing found: the fallback country, otherwise the country of the server's metadata, otherwise the United States. No IP address is used.
- **International**: every release counts, at its main date. **Several countries** (for example `FR, BE, CH`): the earliest release among them.
- **Votes**: a film a few days old has almost no TMDb votes yet (median 9 for films under a month, from a survey of 2,800 titles). The minimum number of votes (100 by default, the most-voted quarter of films released one to two months ago; a quarter of it for a series) grows over the first 30 days, and the rating is weighed against a neutral prior (6.8, worth 10 votes): 8/10 on 3 votes does not beat 7.5/10 on 400.
- The country also slightly lifts titles from familiar origins in every row (see *Title origin* in [The score](The-score)).

## 5. Content of each row

Each row can show the library only, titles outside the library only (Seerr), or both mixed. See [Extended mode](Extended-mode) for how outside titles are found and placed. The server composes each row; the home-screen script applies that composition, and the row keeps its size.

## 6. Why this title

On the page of a title opened **from a Reco+ row**, a discreet grey line says why it was proposed:

- "Because you liked X" — X is always a watched title (movie seen or half watched, at least one episode), never a mere favourite or request; shown only when the two titles clearly resemble each other (cosine ≥ 0.12, measured on real TMDb metadata);
- "Sequel to X", "New episodes", "Trending this week", "Recently added".

Nothing on the home cards, nothing when the title is opened from elsewhere. **No reason rather than a vague or wrong one.**

## 7. Without Home Screen Sections

The rows do not exist; Reco+ still replaces Jellyfin's suggestions, "More like this" and the movies Suggestions tab. Titles outside the library then get their own row, below the first one of the home screen.

## 8. TV apps

Titles outside the library only exist in the web client (they are added by the script). TV apps see the rows with library titles only.

→ Next: [Extended mode](Extended-mode)
