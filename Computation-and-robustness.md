*English · [Français](Calcul-et-robustesse-fr) · [Home](Home)*

# Computation and robustness

## 1. When lists are computed

Lists are **precomputed** and served from memory: no Jellyfin page waits for Reco+.

- **One account** is recomputed once its activity calms down: 2 minutes without a new playback end, watched mark, favourite or rating (each action postpones it, to group a binge), and at most once every 15 minutes.
- **All accounts** (full computation, scheduled task with visible progress): after library additions, new episodes included (at most once an hour), at start-up if no account has a list yet, or by hand ("Recompute now"). No nightly run by default. A request made while a full computation is running waits and runs right after it, so recent settings are never lost.
- Saving settings or applying a calibration does not recompute by itself: "Recompute now", otherwise each account picks up the new settings at its next activity.

## 2. How a full computation runs

1. Library and histories (one read-only query), Seerr snapshot (requests, watchlists), Jellyfin Enhanced reviews and hidden titles.
2. TMDb current lists and TMDb agreement (with Seerr, cached).
3. Extended-mode exploration for active accounts.
4. Content vectors and "watched together".
5. Every account **in parallel** (half the CPU cores by default): candidates, score, ranking, rows, outside titles and row composition.
6. Lists written (temporary file then rename: never a half-written file).

Memory is bounded everywhere (indexes, caches): a modest server does not fall over because of a computation. A failed computation leaves the previous lists in service. The Seerr exploration of a full computation lasts at most 8 minutes (exploration settings pushed to their maximums): the remaining accounts keep their titles outside the library and are explored at the next computation. A write that fails in the plugin's data folder (full disk, permissions), whatever the file (lists, preferences, history, Seerr caches, secrets), raises an alert that names the files concerned; what Reco+ keeps stays in memory while Jellyfin runs, and the alert goes once every file is written again. Each file is written by one write at a time.

## 3. Compatibility guard

At start-up Reco+ checks the Jellyfin version and every hook it uses (services, controllers and their parameters, history reading, optional plugins).

- A part that no longer fits **switches itself off**, and Jellyfin's normal behaviour comes back for it. Same for a part that throws 5 errors within 10 minutes.
- You are told through Jellyfin's activity log, a red banner on the plugin page, and optionally a webhook (ntfy, Gotify, Discord, JSON).
- Tested versions: the last 3 minor versions of Jellyfin (12.2 to 12.4 today); CI also builds against the latest 12.x packages and checks every week whether a new version is out.

## 4. Living with other plugins

- **Home Screen Sections**: rows are registered with HSS; Reco+ only fills the rows HSS shows to each account.
- **Jellyfin Enhanced**: read without changing anything; its hidden-content filter still applies to Reco+'s suggestions.
- **Media Bar Enhanced**: with its "Personalized Recommendations" option, it shows Reco+'s recommendations.
- The home-screen script is added to the web page on the fly (as Jellyfin Enhanced does), without writing to the web folder; the rewritten page is revalidated on every load.

## 5. Security and privacy

- **Rights**: every list goes through Jellyfin's access rules for the account (libraries, parental control).
- **Secrets** (Seerr key, webhook URL and token): separate file (mode 600), never returned by the API; the page only shows their last 4 characters; the Seerr key and the webhook token are tied to the address they were entered for: an address changed later never receives them, and the page asks you to enter them again; redirects are never followed; the log masks anything that looks like one.
- **External data validated**: TMDb ids, image paths; no HTML coming from outside is inserted into the page. Every input is treated as hostile (an account's request, Seerr's answers, metadata, other plugins' files): size bounded before reading (an oversized request is refused), timeouts, types checked; the integration test checks it with a fake malicious Seerr, a booby-trapped library and absurd requests.
- **Deleted account**: at the next full computation, everything Reco+ kept about it (lists, titles shown, proposals, preferences) is forgotten, and the files are rewritten at once, without waiting for their usual write.
- The **calibration dataset export** is pseudonymised (accounts renamed u01, u02…, no name or id).

← Back: [Home](Home)
