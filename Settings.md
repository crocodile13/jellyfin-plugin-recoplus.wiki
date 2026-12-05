*English · [Français](Reglages-fr) · [Home](Home)*

# Settings

Dashboard → Plugins → Reco+ (or the « Reco+ » entry of the dashboard menu).

The page has one tab per topic:

| Tab | Content |
|---|---|
| State | compatibility checks, last computation, per-account readiness, TMDb agreement for the library, current lists read, effect of the recommendations (started within 7 days, finished within 30, by row and position); at the bottom, the **Diagnostics** box and its "Developer mode" checkbox |
| General | the plugin on or off, what is read besides the history (including titles shown but never opened and TMDb recommendations for the library), ignored accounts (type a name, Enter to add it), interface language, the accounts' country (one or several countries, or international, by name), home activity measurement (from 1.7.0, off by default; what is recorded, how long, accounts and sections, erasing data per account or for all, export) |
| Home | **What Reco+ fills in Jellyfin**: one small card per use (suggestions, movie recommendations, “More like this”) with the section it reads or Jellyfin and its own settings; **settings shared by all sections**: filters and exclusions that apply everywhere (genres and tags excluded everywhere, minimum rating and year, titles already marked), diversity (personalised, calibrated or fixed) and sagas, row size, rows per title at most, titles watched long ago, pinned titles; then **one card per section** in priority order (↑↓, on or off, title, Duplicate, Delete): source and its settings (pinned titles, current list, top-of-list composition…), movies and/or series (or two rows), title, size, repeats, order, anchoring on a liked title, filters (include and exclude for each list filter), outside the library (content, mixing, TMDb thresholds for movies and series). Add a section from a template, or restore the default sections. What depends on Seerr or extended mode is greyed out with the reason when they are off (see [Home rows](Home-rows)) |
| Engine *(advanced)* | every ranking factor (favourites, requests, abandons, similarities, watched together, title origin, freshness, popularity, rating, TMDb agreement, content features) can be switched off or made weaker/stronger (×0.25 to ×3), with its fine settings right under it (how long an abandon or a request counts, "watched together" settings…), greyed out when it is off; history half-life; signals, series, guard rail and similarity between titles at the Expert level; defaults are the evaluated ones |
| Seerr | URL and key, with a **Test** button that uses the values typed in without saving them |
| Extended mode | titles outside the library: on/off, how many and **discovery boldness** (a slider from cautious to bold that sets in one move the exploration's minimum TMDb votes and rating, the genres explored for hidden gems and the daily randomness; measured with a real Seerr: median votes of the proposed titles divided by 2 to 7 when bold, average rating unchanged); (their place on the home screen is set in the Home tab, in the “Titles outside the library” group of each section; like any title, it appears in one row only unless a section repeats titles already shown; the library titles it replaces move down to the next rows, every row keeps its size); sources (each can be switched off): recommendations and similar titles of liked titles, missing parts of sagas, works of recurring directors/creators/writers (in at least two liked works, a saga counting as one; only what shares two genres with those works), the best-rated titles of TMDb overall, of the favourite genres, themes (keywords that describe content, not production: "based on novel or book" or "after-credits scene" are not themes), studios/networks and original languages and of their crossings (genre × theme, genre × language), and little-known gems (highly rated, few votes), read at pages drawn at random each day; adjustable daily noise; the preview shows what each source brought; minimum rating, vote count and movie length (short films left out), never a re-edit of existing films; the Seerr exploration of a full recompute only runs for recently active accounts (a play or just signing in), and at least once a week for the others |
| Notifications | webhook, with a test button |
| Calibration *(advanced)* | method (automatic, learned choice model, coordinate search, neural network) with a warning when the history is too short, result, apply and rollback; see below |
| Preview | what an account currently gets: its home rows in order, as posters, titles outside the library in their place and the reason for each title under it (and, in developer mode, what each extended-mode source brought) |
| Log | developer mode: Reco+'s log in real time (or all of Jellyfin's), filterable, secrets masked |

Settings level (selector at the right of the tabs, remembered per browser); hidden settings keep their value and are saved, and the bottom of each section card says how many settings the other levels add, with a link to show them:

- **Basic** (default): what it takes for everything to work — what Reco+ fills, the home sections (on or off, source, title, movies/series, content), the filters and exclusions that apply everywhere, Seerr, extended mode on/off, ignored accounts, language.
- **Advanced**: to fine-tune — the Engine (ranking factors and their durations) and Calibration tabs, the settings of each section's source (current lists, top of the list), mixing, section filters, diversity and sagas, discovery sources.
- **Expert**: every detailed setting of the engine, the exploration and the calibration statistics.
- **Developer mode** (a checkbox in the Diagnostics box, at the bottom of the State tab: tools, not settings): the Log tab, the calibration data export, the step-by-step path of each calibration method, and what each extended-mode source brought in the Preview.

Each box folds by its title (open by default; the browser remembers the ones I fold, their settings stay saved).

The State tab opens with a summary ("Everything works" or what to look at) and a start-up checklist with one-click actions: run the first computation, **add the Reco+ rows to Home Screen Sections** (enables it and adds the missing rows, as an administrator would in its settings), connect Seerr. After **Save**, a banner offers to recompute and shows the Preview as soon as the computation is done.

**Each user's page.** With the Plugin Pages plugin, every account gets a "Reco+" page in its menu: its country (automatic with the reason, international, one or several countries) and whether it sees titles outside the library. I decide in the General tab which of these settings users may change; when closed, the server decides.

**Language.** The plugin is in English, French, German and Spanish: page, home rows and cards, notifications. *Jellyfin's* (default) follows each person's Jellyfin interface language (otherwise the server's); choosing a language forces it for everyone. Row titles left empty use the default title in the reader's language.

Each box sits with what it adjusts, and the detailed settings of a box only appear at the Advanced or Expert level. Hover (or tap) the **?** next to a setting for its help and default value. A share or a dose is set with a slider, its value shown as a percentage; a number (titles, days, votes) in a field, its unit in the label; the account list is sorted alphabetically; several free or suggested values (genres, tags, people, libraries…) go in a token field: type to search, Enter adds, × removes, a value not in the library is kept. The page uses Jellyfin's components and theme colours. A single **Save** button stores both the settings and any secret you typed.

Calibration is explained in [Calibration and measurements](Calibration-and-measurements).

← Back: [Home](Home)
