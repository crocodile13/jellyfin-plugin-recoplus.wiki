*English · [Français](Rangees-d-accueil-fr) · [Home](Home)*

# Home rows

With the [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) plugin (HSS), Reco+ fills several home rows. Which rows to show, in which order and for which accounts is set in HSS; Reco+ decides their **content**.

## 1. Every row is a section

Since 1.5.0, every home row is an ordinary **section**: one card per section on the Home tab, all with the same possible settings (only their values differ). The rows of earlier versions are simply the sections created by default, with their old identifiers, so HSS's table and each account's own choice do not move on upgrade.

| Default section | Source | What it looks for |
|---|---|---|
| **For you** | account ranking, pinned titles on top | the top of the account's ranking: pinned titles, then its best titles |
| **Trending**, **Most popular of all time**, **Best rated of all time** (from 1.7.0), **New releases**, **Upcoming** (with Seerr) | TMDb current list | TMDb's lists, ordered by an adjustable blend of TMDb's order and the account's taste (see below) |
| **Recently added for you** (« New for you » before 1.8.0) | titles added to the library lately, whatever their release date (films released lately: « New releases ») | recent arrivals **that** rank in the account's top quarter by taste: a quiet month does not fill it with anything |
| **Because you liked X** (1 to 3) | account ranking, anchored | around a title the account watched and liked (most liked and recent first, never two from the same saga): the titles that resemble it most. Fewer than 6 close titles: the next liked title |
| **Movies for you**, **Series for you** | account ranking | the rest of the ranking, split by default (merged: "More for you") |

**Folded cards.** Each card fits on one line: switch, title and a summary (source, kinds, content; for an anchored section, the liked titles it takes: #1, #2, #3…, or #1 to #3 for a section of three rows). A click opens it; the browser remembers which cards are open. Opened, each group of settings (source, movies or series, display, order, filters, titles outside the library) has its frame, and what goes together has its own: top-of-list composition, anchoring, years and rating, TMDb thresholds, and for each filter its “include” and “exclude” fields side by side. At the bottom, a discreet line says how many settings the advanced and expert levels add.

**Edit several sections.** The “Edit several sections” button turns the cards into a plain checklist: each card is just a box named after the section, with its summary (“off” when it is); its tools (order, duplicate, delete, unfold) come back when the mode ends. A “Select all” box ticks every section, or none (from 1.8.0; before, shortcut links). With two sections ticked, an editor shows the settings they all have: the common value, or “different values”. Each setting says whether it is “unchanged” or “changed”; only what changed is applied, to all of them, on “Apply” (then Save), and “Apply” stays greyed while nothing changed. Leaving the mode with changes not applied asks first. For a filter, I add or remove values without erasing the others; a value only some sections have is dashed. Titles stay per section.

**Several rows from one anchored section** (from 1.8.0). An anchored section has a “Number of rows” setting (1 to 5, 1 by default): each row is built around the next liked title, in place of duplicating the section. A new installation has a single “Because you liked…” section of three rows; an installation updated from before keeps its three sections.

**Card order = priority.** When a title would suit several sections, the highest card takes it; the following ones choose among what is left. ↑ and ↓ on each card change the priority; the display order stays HSS's. A section that HSS does not show to an account reserves nothing for it.

**Repeats.** By default a title appears in one row only. A section can take back a title already shown higher up when it is among its own best (setting "repeats titles already shown: among its best N %", 0 % by default), never in the row just above, and never in more rows than "rows per title at most" (shared settings).

**On, off, add, duplicate, delete.** A section turned off no longer exists on the home screen: neither computed nor read from TMDb, it leaves HSS's list at the next Jellyfin restart (until then it is empty, so hidden); its settings are kept. **Add a section** from a template (a blank one — the account's ranking, nothing special — then one per kind of default section), **Duplicate** a card, **Delete** one (it also leaves HSS's table and the accounts' own choices; recreated later, it is new again), or **Restore the default sections**. A new section is ticked once in HSS's table and for the accounts that have their own choice.

"For you" can be turned off too: it then reserves nothing, and the ranking continuation starts at the account's first title. Its pinned titles (new episodes, next part of a saga, a request that just arrived) go to the top of the following sections, within their filters.

## 2. What every section can set

- **Source**: the account's ranking (all its possible titles, from most to least to its taste), the library's new arrivals (added within N days, optionally only those in the top of the ranking), or a TMDb current list (with Seerr). The settings of the source sit right under it: pinned titles on top, the list and its period, titles read, released within, top-of-list composition (below).
- **Movies, series, both, or two rows** (each half with its own title).
- **Title, size, minimum titles** (fewer: the row stays empty, so hidden, and reserves nothing), **repeats**.
- **Order**: by source and taste, recently added or released, best rated, or daily shuffle; **share of taste** and **daily renewal** for a current list; the section's **diversity strength** (from 1.7.0, see below).
- **Already seen and sagas** (from 1.8.0, each section its own; an update kept the value of the shared setting from before in every section):
  - **also suggest what the account has already marked** (rated or put in favorites without playing it here; off by default);
  - **the saga rule** (one part per saga, the first not yet watched; on by default): off in "New releases", the new instalment of a saga shows even when the earlier ones were not watched;
  - **also offer a title watched a very long time ago** and its number of years (a current list only; off by default, 3 years);
  - **another version of a title already watched** (experimental): a remake, a reboot or a new adaptation of a title the account watched (the same title, another year, a writer or creator in common or the TMDb keyword "remake" or "reboot"; a sequel is not one) moves down the row by the share chosen, 100 % sets it aside; **unless better rated or more popular** than the version watched (on by default). 0 % by default: nothing changes.
- **Anchoring** (below), **filters** (below).
- **Outside the library**: content (library, outside the library, or mixed), how to mix (one every N cards, or freely by the engine's joint ranking, with a minimum, a maximum and "discovery" slots), minimum TMDb votes **for movies and for series** (two visible values; a series' default is a quarter of a movie's, as TMDb counts about four times fewer votes for series), reliable TMDb rating, TMDb popularity (current lists), minimum taste.

## 3. Anchoring: "Because you liked X"

"Because you liked" is not a source but a setting of any section: **anchored on a title the account liked**. Anchored sections take the liked titles in card order (the first gets the most telling one), never the same one and never two from the same saga; a section whose liked title does not have enough close titles moves on to the next one. **Share of similarity** (70 % by default): likeness to the liked title against the account's taste. The three default "Because you liked" sections are ranking sections anchored this way, computed exactly as before 1.5.0. An anchored section on another source (a current list, new arrivals) takes the titles of that source that resemble the liked title most; this simple rule will be measured later.

## 4. Top of the list (account ranking source)

Under the "account ranking" source, each section sets the composition of its top of the list:

- **Daily randomness** (0 % by default): a share of the top of the list drawn at random among everything that can be proposed, at positions drawn at random. The draw changes every day and stays the same during the day.
- **Minimum movies** and **minimum series**: if some are missing, the best ranked move up in place of the last of the other kind.
- **Top of the list** (titles): how many first titles these apply to; 0 = the section's size.

It has no effect in an anchored section or one sorted in another order (they reorder all their titles). The account's presented list (what "For you" shows as is, and the suggestions read) has the composition of the first active section it concerns ("For you" by default); it also orders new arrivals. A ranking section with another composition gets its own presented list. Before 1.5.0 this was one shared setting of the Lists tab: on upgrade, its values are copied into every ranking section, so the home screen does not change.

## 5. Filters

Each list filter of a section — **genres**, **tags and keywords** (always two separate filters), Jellyfin libraries, people, studios or networks, production countries, original language — has two fields: **Include (at least one)** and **Exclude**; both empty, nothing is filtered. Plus years and minimum audience rating. A field takes several values: type to search your library's values, Enter (or a click on a suggestion) adds one, × removes it, Backspace in the empty field removes the last; a value your library does not have yet is kept as typed. Outside titles go through the same filters.

**Shared settings** (top of the Home tab), on top of each section's own filters: **genres excluded everywhere** and **tags and keywords excluded everywhere**, minimum audience rating and year. They are the only way to filter what reads no section: "More like this" and the pinned titles (new episodes, next part of a saga). Diversity is set there too; from 1.8.0, what to do with the titles already seen is set in each section (below).

**Diversity within each section** (from 1.7.0, shared setting, off by default). By default, diversity (pushing back a title too close to those placed above) is computed once, on the account's whole list: a filtered section inherits an order where a title may have been pushed back for resembling titles it will never show. Turned on, each section ordered by taste (ranking or new arrivals, neither anchored nor a current list) applies diversity to its own titles, after its filters, at its own strength (the section's “diversity strength”, 100 % = the shared one, 0 = pure taste order). Measured on the bench (23 accounts, two genre sections added): small differences going both ways (ranking continuation, movies 29 % → 31 % in the account's tastes, series 25 % → 24 %, Drama section 23 % → 21 %, held-out titles found on the home screen 44 % → 46 %), hence off by default.

## 6. What Reco+ fills in Jellyfin

At the top of the Home tab, one small card per use, with only its own settings:

- **Suggestions** (banners such as Media Bar Enhanced, some apps): the section read ("For you" by default), the anchored sections in turn, or Jellyfin; arrived request on top or not. Library titles only.
- **Movie recommendations** (the movies' Suggestions tab, Media Bar Enhanced): the "Because you liked" categories (default), one category per anchored section, a section, or Jellyfin; arrived request on top or not. Movies of the library only.
- **More like this**: on or off, and how much it follows the account's taste. It reads no section.

A use keeps the filters and order of the section it reads; that section is computed for it alone, as if it were the only row, even when off on the home screen. On top: with a section that carries the pinned titles, the pinned titles as on the home screen; with another section, only a request that just arrived (a new episode does not get past the filters of a section that did not pick it). **A deleted section**: the use falls back to Jellyfin, and its card says so.

## 7. Movies, series, or both

Each section can show movies and series, movies only, series only, or be **split into two rows** (each with its title). On Save, Reco+ updates each account's HSS home screen: where the row was shown, its two halves take its place (and the other way round when merged back).

## 8. Current lists (with Seerr)

At each full computation, Reco+ reads the TMDb lists its sections use: trending (this week or today), the most voted titles of all time, new releases and upcoming, movies and series (40 of each by default, more with renewal, cached 6 hours; identical reads are shared between sections). Trending follows the moment; "Most popular of all time" brings safe bets the account has not watched yet. Every original language is read (an earlier version only read titles in the server's language).

- Each account only sees what it has not watched.
- Order: `0` = TMDb's order, `1` = the account's taste alone, a blend in between ("share of taste").
- **Renewal every day** (0 to 1; 0.6 for the most popular of all time, 0.3 for the others): each day a new draw among the titles read, the best placed coming out most often and those further down now and then; the same list all day long (the draw depends on the day, the account and the list). 0 = fixed order.
- A title already watched never appears, unless the section's option "also offer a title watched a very long time ago" is on (off by default; 3 years): watched to the end, never abandoned or hidden.
- Outside the library, only what matters and suits the account: minimum TMDb popularity, votes and rating (Trending: TMDb popularity 25 and 6/10, no vote minimum — December 2026 survey: 9 box-office titles out of 11 instead of 6, no title without an audience, whereas votes dropped releases 1 to 3 months old and let through those of the day before; Most popular of all time: 1,000 and 250 votes, 6.5/10; a title not released yet only enters "Upcoming"), and a **minimum taste** (the title must rank, for this account, at least as well as an adjustable share of its library). These values come from a survey of 2,800 titles of TMDb's lists: a title with a few dozen votes is almost unknown. "Upcoming": not released yet, so neither votes nor rating: the most anticipated (TMDb popularity 5 at least) and the account's taste.
- **List ranking** (from 1.7.0, a setting of each list section): "TMDb order filtered by the thresholds" (default), or "audience and rating blended": each title is ranked against the other titles read from the same list (rank of its popularity and of its reliable rating, blended by the "share of the rating against the audience", 40 %), and the best share is kept ("share kept", 70 %), with no fixed threshold; then the account's tastes, as before. On a first survey (December 2026), 10 box-office titles out of 11 kept against 9 with the thresholds; a second survey will decide whether it becomes the default. "Upcoming" always ranks by anticipation.
- **Checked against real charts** (TMDb lists of 6 December 2026 compared with the box office in France and the United States, Netflix and Prime Video top 10 and IMDb), they changed in 1.7.0:
  - **Trending, series**: half were old shows still viewed on TMDb (The Simpsons, One Piece…), on no real chart. A series whose current season started more than 60 days ago now **moves down** (its place counts double) without being removed; it is a setting of each list section ("Series pushed back without a season newer than (days)", 0 elsewhere). The criterion is the season start, not the last episode: a show aired every week for years is not trending for all that.
  - **Rating of new titles**: their first ratings are often harsh; the minimum rating is lowered by up to 0.5 on release day, the gap vanishing over 30 days (like the vote minimum). The week's #1 trending series (5.8 on 52 votes) was left out.
  - **Most popular of all time**: 80 titles per kind instead of 40 (a heavy viewer has seen almost all of the first 40, which stop at the 2008-2019 years), and a second read of **animation and family** (same sort), mixed one for two: neither Frozen, nor The Lion King, nor Toy Story were among the 40 most voted.
  - **New releases**: the general list (sorted by worldwide popularity) had none of the week's French box-office films; a second read of the releases **in the language of the accounts' countries** is mixed in the same way (Seerr cannot be asked for a country, only an original language; it is added, never replacing the general list).
- **Best rated of all time** (default section from 1.7.0): TMDb's best rated among titles with many votes (5,000 for a film, a quarter for a series, rating 8 at least), renewed daily, slightly tilted by taste. On for a new install; added **off** on upgrade (the home screen does not change: I switch it on if I want it).
- **Era correction** (from 1.7.0, all-time lists, 50 % by default): TMDb mostly grew after 2008, so a classic has far fewer votes than a recent film of equal renown (among the 40 most voted films, none before 1990 but The Godfather). Each title is therefore compared with the titles of its era: for each release-date window, Reco+ reads the median votes of its 20 most voted titles, interpolated continuously by year; a title's votes are divided by (its year's reference / the highest reference) ^ strength. Only eras older than the most voted one are lifted: after it, few votes means "too recent to have proved itself". "Most popular" ranks by these corrected votes; "Best rated" lowers its vote minimum by the same factor, era by era. In the integration test, 12 Angry Men, Modern Times, The Good, the Bad and the Ugly or Grave of the Fireflies get in. Setting of each list section ("Era correction", 0 = raw votes, 100 % = every era counts as much). Not to be confused with the decade in the account's tastes, which lifts the eras the account watches ("Decade" weight, Engine tab).
- The trend also enters the **popularity bonus** of every section (see [The score](The-score)).

**New releases** leans little on the account's taste (30 % by default): it shows what has just come out **in the account's country** (60 days by default), in theaters, digital or TV, movies and series, from the library and from TMDb. A title out in the United States but not yet in France is not "new" for a French account.

- **Country of each account**: chosen by me (administrator) for everyone, or by each account on its Reco+ page (Plugin Pages), or detected automatically from the browser time zone, the browser and Jellyfin interface languages, the usual subtitle languages, and a little from the audio languages (many people watch in the original version) and the server's language. Nothing found: the fallback country, otherwise the country of the server's metadata, otherwise the United States. No IP address is used. Each clue votes for a country with its weight, the strongest wins: time zone 3, browser language 2, Jellyfin interface language 2 (a language without a country, like "fr", counts half), subtitles 1, audio 0.5, server 0.5; the languages of one country are capped together at 2.5, so a Belgian with a French-from-France browser stays in Belgium. From 1.7.0, these weights can be set at the expert level (General tab, "Accounts' country detection"); 0 ignores a clue.
- **International**: every release counts, at its main date. **Several countries** (for example `FR, BE, CH`): the earliest release among them.
- **Votes**: a film a few days old has almost no TMDb votes yet (median 9 for films under a month, from a survey of 2,800 titles). The minimum number of votes (100 for a movie and 25 for a series by default, the most-voted quarter of films released one to two months ago) grows over the first 30 days, and the rating is weighed against a neutral prior (6.8, worth 10 votes): 8/10 on 3 votes does not beat 7.5/10 on 400.
- The country also slightly lifts titles from familiar origins in every section (see *Title origin* in [The score](The-score)).

## 9. Content of each section

Each section can show the library only, titles outside the library only (Seerr), or both mixed. See [Extended mode](Extended-mode) for how outside titles are found and placed. The server composes each row; the home-screen script applies that composition, and the row keeps its size.

## 10. Why this title

On the page of a title opened **from a Reco+ row**, a discreet grey line says why it was proposed:

- "Because you liked X" — X is always a watched title (movie seen or half watched, at least one episode), never a mere favourite or request; shown only when the two titles clearly resemble each other (cosine ≥ 0.12, measured on real TMDb metadata);
- "Sequel to X", "New episodes", "Trending this week", "Recently added".

Nothing on the home cards, nothing when the title is opened from elsewhere. **No reason rather than a vague or wrong one.**

## 11. Without Home Screen Sections

The rows do not exist; Reco+ still replaces Jellyfin's suggestions, "More like this" and the movies Suggestions tab. Home Screen Sections is the real form of the Reco+ home screen: without it (or without File Transformation, which it needs), the configuration page says so in large print, at the top of every tab, with the repository where to find it.

Otherwise, the **standalone row without Home Screen Sections** (Extended mode tab, with Seerr) adds a single row of titles outside the library, below the first one of the home screen: the titles found from the account's tastes, at the size of the main section, without those of the current lists or the other sections. It scrolls like Jellyfin's rows (arrows, mouse wheel); a poster opens the title's Seerr page if its public address is set, otherwise its TMDb page. Since 1.7.0 it is off on a new installation; an upgraded installation keeps it as it was.

## 12. TV apps

Titles outside the library only exist in the web client (they are added by the script). TV apps see the rows with library titles only.

→ Next: [Extended mode](Extended-mode)
