*English · [Français](Ressemblance-entre-titres-fr) · [Home](Home)*

# Similarity between titles

Reco+ measures similarity in two complementary ways: by **content** (what titles are) and by the **people** of the household (who watches them together).

## 1. Content: one vector per title

Each title becomes a list of features, each with a base weight:

| Feature | Weight | Note |
|---|---|---|
| Director | **1.3** | |
| Genre | **1.0** | |
| Creator (series) | **1.0** | |
| Main actor | **0.7** | the first 8 in the credits |
| Writer | **0.6** | |
| Kind (movie / series) | **0.6** | stronger: movies go rather to those who watch movies |
| TMDb keyword | **0.5** | "time travel", "samurai"… |
| Release decade | **0.5** | |
| Studio | **0.35** | the first 3 |
| Original language, production countries | **0** | optional, off by default (not evaluated) |

This base weight is multiplied by the feature's **rarity** in the library (TF-IDF: `ln((n + 1) / (d + 0.5))`, n titles, d titles having it). A director present in 3 titles weighs much more than "Drama", present in half. An adjustable BM25 variant damps heavily described titles.

The vector is then normalised: the similarity of two titles is the **cosine** of their vectors (0 = nothing in common, 1 = identical).

For speed, dot products between all titles are precomputed (within a memory limit; beyond it, computed directly).

## 2. Taste against a title

From the vectors, three measures for each candidate:

- **Overall tastes**: similarity to the account's **profile** (weighted mean of its liked titles, minus its rejections). Pushes up what fits its dominant tastes.
- **Closest liked title**: the strongest similarity to **one** liked title, weighted by how much that title is liked. Pushes up what extends a specific taste, even a minor one: a single Miyazaki watched and liked is enough.
- **Distance from abandons**: the strongest similarity to a rejected title. Subtracted from taste: what resembles an abandon goes down.

## 3. "Watched together" in the household

Two titles are linked when the **same accounts** liked both (item-to-item collaborative filtering):

`link(i, j) = accounts liking i and j / (√(accounts liking i × accounts liking j) + 10)`

- The **+10** (shrinkage, Ferrari Dacrema et al., 2019) slows down links backed by few viewers: one person who watches everything does not link every title to every other one.
- At least **2 accounts** in common are needed for a link.
- A candidate's value is the sum of its links to the account's liked titles, weighted by their signal.

On a small household this signal is weak (weight 0.3); content does most of the work.

## 4. And TMDb?

TMDb recommendations, learned from all its users, complement what a household of a few accounts cannot learn alone. They enter as a **reserved bonus** ("TMDb agreement", see [The score](The-score)) and as a source of [extended mode](Extended-mode), not in the similarity itself.

→ Next: [The score](The-score)
