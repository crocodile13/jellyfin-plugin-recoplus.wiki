*English · [Français](Du-score-a-la-liste-fr) · [Home](Home)*

# From score to list

Sorting by score is not enough: five movies of the same genre in a row, part 4 of a saga whose part 1 was never seen, or the same list every day would be poor recommendations. The final ranking adds these rules, in this order.

## 1. Diversity (three modes, shared settings of the Home tab)

- **Personalised** (default): the list is as varied as what the account likes. Several diversity strengths (MMR, Carbonell & Goldstein 1998) are tried, and the list kept is the one whose variety is closest to that of the liked titles: an eclectic viewer gets a varied list, a one-genre fan a focused one.
- **Calibrated** (Steck, RecSys 2018): each genre's share in the list follows its share in the history (70 % thrillers watched → about 70 % proposed, not 100 %).
- **Fixed**: the same strength for everyone (setting “Diversity strength”, 0.3 by default).

Diversity strength: each placed title is compared with those already above, and loses part of its score if it resembles them too much. Off, it is the pure order of tastes; stronger, the list varies more, at the cost of raising titles slightly less to the account's taste.

## 2. Sagas

- **One entry per saga**, and it is the **first part not yet seen**: never part 4 when part 1 was not seen. True in every row, and for titles outside the library.
- A saga is recognised from three clues: the movie's TMDb collection, Jellyfin collections, and the name ("Overlord" then "Overlord: The Sacred Kingdom": same original language, a studio or author in common, and no TMDb collection saying otherwise). A movie that continues a series comes after the series.
- A Jellyfin collection mixing several TMDb collections (a filmography, "Marvel") or larger than 12 titles is a **thematic group**: at most two entries, never a "first part".
- A sequel whose start is not in the library (TMDb keyword "sequel", no known saga) comes after everything else.

## 3. At the top: what is new in what the account follows

For **45 days** after arriving, and at most **3 titles**, ahead of the rest:

- new episodes or a new season of a series watched on this server and nearly caught up (no like needed, just a positive signal);
- for a series liked but not watched here: only episodes aired recently;
- the next part of a saga whose earlier parts were watched.

And first of all, for 3 days by default: a title the account **requested** that has just arrived in the library (at the top of "For you", of the suggestions read by banners such as Media Bar Enhanced, or both: adjustable; 0 = never). Afterwards it is ranked like any other title. A title requested but not arrived yet, or only watchlisted, is never pinned. The filters that apply everywhere apply too (shared settings of the Home tab).

## 4. Presentation

Applied after ranking, without changing the taste:

- **Filters that apply everywhere** (shared settings of the Home tab): genres and tags excluded everywhere, minimum rating, minimum year. A title without a rating or year passes. Each section adds its own filters (include and exclude, see [Home rows](Home-rows)).
- **Top-of-list composition** (setting of each section whose source is the account ranking; the presented list has the one of the first active section, "For you" by default): **minimum** movies and series in the top of the list (if some are missing, the best ranked move up in place of the last of the other kind) and **daily randomness** (0 % by default: a share of the top of the list drawn at random among everything that can be proposed, at positions drawn at random; the draw changes every day and stays the same during the day).
- Titles already **marked** (rated, favourite, requested) are not proposed: they are known (setting to propose them anyway).

## 5. Where this list is used

- The "For you" row and the other [home rows](Home-rows);
- `/Items/Suggestions` (in Jellyfin: random titles), read by some apps and by banners such as Media Bar Enhanced (with its "Personalized Recommendations" option);
- the "Because you watched X" categories of the movies Suggestions tab (`/Movies/Recommendations`, also read by Media Bar Enhanced), drawn from the whole history (Jellyfin: the last 7 movies watched);
- for these two uses, the home section they read is chosen at the top of the Home tab, "What Reco+ fills" (see [Home rows](Home-rows));
- "**More like this**" on a title page: content similarity to the title shown, a little of the account's taste (25 %), and the next part of a saga first.

→ Next: [Home rows](Home-rows)
