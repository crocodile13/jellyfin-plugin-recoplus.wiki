*English · [Français](Du-visionnage-au-gout-fr) · [Home](Home)*

# From viewing to taste

Every title an account touched gets a **signal**: a positive number (liked), zero (neutral, in progress) or negative (abandoned, rejected). The account's taste is made of these signals.

## 1. Base signal

**Movie**

| Situation | Signal |
|---|---|
| watched in full, or **70 %** or more | **1** |
| less than **5 %** (channel hopping) | 0 |
| between 5 % and 70 %, last played less than **30 days** ago | 0 (in progress: a movie can be watched in two sittings) |
| between 5 % and 70 %, nothing for 30 days | **−0.5** (abandon) |

**Series**

- Abandon (**−0.5**): at most **2 episodes** watched, less than **10 %** of the series, a series of at least **6 episodes**, nothing for 30 days. A 3-episode miniseries is not "abandoned" after 2.
- Otherwise the weight follows the **time actually watched**: `min(1, ln(1 + hours) / ln(1 + 7.5))`. It reaches 1 around 7.5 hours; 150 fifteen-minute episodes weigh less than 150 forty-five-minute ones (unknown runtime: 45 min per episode).

## 2. What the account said explicitly

Applied in this order, on top of the base signal:

1. **Hidden everywhere** in Jellyfin Enhanced ("not interested"): **−1**, whatever else. The title is never proposed again, and what resembles it goes down.
2. **Favourite**: `max(signal, 0) + share`. The whole series counts 1, a season **0.6**, episodes **0.3** (reached at 3 episodes) — liking an episode is not liking the series.
3. **Rewatch** (optional, off by default): a rewatched movie or episodes strengthen a liked title; never makes up for an abandon.
4. **Rating** (Jellyfin Enhanced review, scaled to −1…+1; Jellyfin like or thumbs): it wins both ways. A good rating makes even a stopped title liked; a bad one makes even a watched title rejected.

A "Like" on a **watchlisted** title not yet watched is an intent to watch, not a review (Seerr and Jellyfin Enhanced mirror the watchlist into "Like"). Once the title is watched, a Like left in place counts as a review.

## 3. Liked but not watched here

A title liked (thumbs, favourite) but never played on this server — seen elsewhere, or a misclick — counts as taste at **half weight** (×0.5), without a date so without ageing: it guides without dominating.

## 4. Requests and watchlists (Seerr)

A **requested** title never started is a declared intent, **short term**:

- weight **0.6** (watchlist: **0.4**), halved every **21 days**, ignored after **90 days**;
- as soon as the title is watched, that viewing counts instead;
- it feeds the taste, but **never pushes its own title**: see [The score](The-score#5-requested-titles).

## 5. Time passing

A positive signal ages: it is multiplied by `½^(age / 90 days)` (90-day half-life, the MovieLens value reported by Larrain, Parra et al., RecSys 2015), never below **0.25**. A title watched long ago still counts, but less. A title with an unknown date (bulk mark) counts 0.25 directly.

"Power" variant (adjustable): `1 / (1 + age / 90)`, which keeps a longer tail.

**Negative** signals do not age: an abandon stays an abandon.

## 6. From signals to taste

An account's taste is:

- its **liked titles** (signal > 0) and their weights;
- its **rejected titles** (signal < 0);
- a **profile**: the weighted mean of the liked titles' content vectors, minus that of the rejected ones (×0.6) — see [Similarity between titles](Similarity-between-titles);
- optionally (off by default): a **current taste** (last 5 liked titles) and a taste per **time of day** (night 0–6, morning 6–12, afternoon 12–18, evening 18–24, in the server's time zone or the one set in the General tab): one list is then computed per slot and served by the hour.

→ Next: [Similarity between titles](Similarity-between-titles)
