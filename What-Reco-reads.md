*English · [Français](Ce-que-Reco-lit-fr) · [Home](Home)*

# What Reco+ reads

Reco+ asks nothing of the accounts: it reads what already exists. Each optional source can be switched off (General tab); without it, the rest works.

## Always

| Source | What is taken from it |
|---|---|
| **Jellyfin watch history** (`UserData` table, one read-only query) | for each account and title: watched or not, playback position (share watched), play count, last date, episodes watched of a series |
| **Favourites** | movie, series, season or episode as favourite, each at its own level |
| **Jellyfin rating** (like, thumbs) | an explicit opinion, positive or negative |
| **Library metadata** | genres, keywords (TMDb), studios, main actors, directors, writers, creators, year, kind (movie/series), date added, community and critics rating, collections, episode runtime, original language and countries |
| **Account rights** | allowed libraries, parental control, blocked tags: every list goes through Jellyfin's rules |

**Ignored accounts** (guest, test, child…) get no Reco+ recommendations and their history does not count for the household.

## Optional

| Source | What is taken from it | Without it |
|---|---|---|
| **Jellyfin Enhanced** (read without changing anything) | each account's 1–5 star reviews; titles hidden everywhere ("not interested") | no household reviews, no hidden titles |
| **Playback Reporting** | the date of the **first** real play of each title (Jellyfin only keeps the last); plays of old files replaced by Radarr/Sonarr attached to the current title | less precise dates (mostly useful to calibration) |
| **Seerr** | requests and watchlists of each linked account; number of TMDb votes behind each rating; TMDb recommendations of liked titles; current lists (trending, most popular of all time, new releases, upcoming); all of extended mode | no extended mode, no current lists, no TMDb agreement |
| **Browser** (home-screen script) | the time zone and languages of the signed-in account's browser, to guess its country (new-release dates, title origin); nothing else | country taken from Jellyfin's languages, else the server's |
| **Each user's Reco+ page** (Plugin Pages) | what the account chose there, if I open it to them: its country, turning off titles outside the library | server settings |
| **Titles shown without being opened** | the home-screen script notes, once a day, each card of a Reco+ row that stayed at least one second on the signed-in account's screen (tab in the foreground), and the titles it opens | no "shown without being opened" effect |
| **Home activity** (from 1.7.0; off by default, not advised for a small household) | if I turn it on (General tab, "Home activity measurement"), the home-screen script records the cards seen, opened and requested in the Reco+ sections, with the section, the place and the section's settings at that moment; I choose the kinds recorded, the detail (per account, or totals only with no account or title), how long it is kept (90 days by default), the accounts and sections measured, and whether everyone may refuse on their page. Summary in the State tab, pseudonymised export; "Erase data" erases at once, for the chosen accounts or for all, this activity, the titles shown and the suggestion ledger (never Jellyfin's history) | nothing is recorded |

## Unknown dates and bulk marks

- A title marked watched without a date, or **bulk**-marked (at least 4 titles "started" — or "finished" — less than 2 minutes apart), counts as an **old** taste: neither ignored nor mistaken for yesterday's favourite.
- A title started long before and bulk-marked as finished keeps its real start date.
- With Playback Reporting, the date of a title is its last **real** play, which "mark as watched" does not rewrite.

## Duplicates

A title present twice (same TMDb id, e.g. in two libraries) is proposed once, and not at all if either copy was watched.

## What Reco+ sends anywhere

Nothing leaves the server except calls to **your** Seerr (which queries TMDb) and, if you set one up, the notification **webhook**, which only receives alerts (a part switched off, a failed computation), never watch data. Nothing is ever requested automatically: a "Request" button acts on behalf of the account, with its own Seerr permissions and quotas.

→ Next: [From viewing to taste](From-viewing-to-taste)
