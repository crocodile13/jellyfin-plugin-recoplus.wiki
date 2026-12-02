*English · [Français](Reglages-fr) · [Home](Home)*

# Settings

Dashboard → Plugins → Reco+ (or the « Reco+ » entry of the dashboard menu).

The page has one tab per topic:

| Tab | Content |
|---|---|
| State | compatibility checks, last computation, per-account readiness, TMDb agreement for the library, current lists read, effect of the recommendations (started within 7 days, finished within 30, by row and position); at the bottom, the **Diagnostics** box and its "Developer mode" checkbox |
| General | what is replaced in Jellyfin: for the suggestions (banners such as Media Bar Enhanced) and the movies' Suggestions tab, the home section that fills them (library titles only, computed for that usage alone) or Jellyfin; “More like this”; for each, where it shows and what reads it, what is read besides the history (including titles shown but never opened and TMDb recommendations for the library), ignored accounts, interface language |
| Home | custom sections (“Add a section”: source, sorts, content, filters, order, size) and priority order; one line per Home Screen Sections row, in allocation order: on or off, title, movies and/or series (or two separate rows), content (library only, outside the library only, or mixed); current lists (trending period, titles read, share of taste in the order); how to mix (one every N cards, or freely by the engine's joint ranking on the signals both kinds of titles have: taste, rating, recent release; optionally a minimum number of outside titles shown and "discovery" slots for the best-rated ones); row size. What depends on Seerr or extended mode is greyed out with the reason when they are off |
| Lists | what is shown, applied after ranking: share of daily randomness, minimum movies / series, excluded genres, minimum rating and year, whether titles already marked (rated, favourite, requested) are proposed, diversity (personalised, calibrated or fixed), sagas, what is new in what the account follows |
| Engine *(advanced)* | every ranking factor (favourites, requests, abandons, similarities, watched together, title origin, freshness, popularity, rating, TMDb agreement, content features) can be switched off or made weaker/stronger (×0.25 to ×3), with its fine settings right under it (how long an abandon or a request counts, "watched together" settings…), greyed out when it is off; history half-life; signals, series, guard rail and similarity between titles at the Expert level; defaults are the evaluated ones |
| Seerr | URL and key, with a **Test** button that uses the values typed in without saving them |
| Extended mode | titles outside the library: on/off, how many and **discovery boldness** (a slider from cautious to bold that sets in one move the exploration's minimum TMDb votes and rating, the genres explored for hidden gems and the daily randomness; measured with a real Seerr: median votes of the proposed titles divided by 2 to 7 when bold, average rating unchanged); (their place on the home screen is set in the Home tab; each outside title goes to one row only, the library titles it replaces move down to the next rows, every row keeps its size); sources (each can be switched off): recommendations and similar titles of liked titles, missing parts of sagas, works of recurring directors/creators/writers (in at least two liked works, a saga counting as one; only what shares two genres with those works), the best-rated titles of TMDb overall, of the favourite genres, themes (keywords that describe content, not production: "based on novel or book" or "after-credits scene" are not themes), studios/networks and original languages and of their crossings (genre × theme, genre × language), and little-known gems (highly rated, few votes), read at pages drawn at random each day; adjustable daily noise; the preview shows what each source brought; minimum rating, vote count and movie length (short films left out), never a re-edit of existing films; the Seerr exploration of a full recompute only runs for recently active accounts (a play or just signing in), and at least once a week for the others |
| Notifications | webhook, with a test button |
| Calibration *(advanced)* | method (automatic, learned choice model, coordinate search, neural network) with a warning when the history is too short, result, apply and rollback; see below |
| Preview | what an account currently gets: its home rows in order, as posters, titles outside the library in their place and the reason for each title under it (and, in developer mode, what each extended-mode source brought) |
| Log | developer mode: Reco+'s log in real time (or all of Jellyfin's), filterable, secrets masked |

Settings level (selector at the right of the tabs, remembered per browser); hidden settings keep their value and are saved:

- **Essential** (default): what it takes for everything to work — what Reco+ replaces, the home rows (on or off, title, movies/series, content), Seerr, extended mode on/off, filters and excluded genres, ignored accounts, language.
- **Advanced**: to fine-tune — the Engine (ranking factors and their durations) and Calibration tabs, current lists, mixing, top of the list, sagas, discovery sources.
- **Expert**: every detailed setting of the engine, the exploration and the calibration statistics.
- **Developer mode** (a checkbox in the Diagnostics box, at the bottom of the State tab: tools, not settings): the Log tab, the calibration data export, the step-by-step path of each calibration method, and what each extended-mode source brought in the Preview.

The State tab opens with a summary ("Everything works" or what to look at) and a start-up checklist with one-click actions: run the first computation, **add the Reco+ rows to Home Screen Sections** (enables it and adds the missing rows, as an administrator would in its settings), connect Seerr. After **Save**, a banner offers to recompute and shows the Preview as soon as the computation is done.

**Each user's page.** With the Plugin Pages plugin, every account gets a "Reco+" page in its menu: its country (automatic with the reason, international, one or several countries) and whether it sees titles outside the library. I decide in the General tab which of these settings users may change; when closed, the server decides.

**Language.** The plugin is in English, French, German and Spanish: page, home rows and cards, notifications. *Jellyfin's* (default) follows each person's Jellyfin interface language (otherwise the server's); choosing a language forces it for everyone. Row titles left empty use the default title in the reader's language.

Each box sits with what it adjusts, and the detailed settings of a box only appear at the Advanced or Expert level. Hover (or tap) the **?** next to a setting for its help and default value. A share or a dose is set with a slider, its value shown as a percentage; a number (titles, days, votes) in a field, its unit in the label; account and genre lists are sorted alphabetically. The page uses Jellyfin's components and theme colours. A single **Save** button stores both the settings and any secret you typed.

Calibration is explained in [Calibration and measurements](Calibration-and-measurements).

← Back: [Home](Home)
