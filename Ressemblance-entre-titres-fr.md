*[English](Similarity-between-titles) · Français · [Accueil](Accueil-fr)*

# Ressemblance entre titres

Reco+ mesure la ressemblance de deux façons complémentaires : par leur **contenu** (ce qu'ils sont) et par les **gens** du foyer (qui les regarde ensemble).

## 1. Le contenu : un vecteur par titre

Chaque titre devient une liste de caractéristiques, chacune avec un poids de base :

| Caractéristique | Poids | Remarque |
|---|---|---|
| Réalisateur | **1,3** | |
| Genre | **1,0** | |
| Créateur (série) | **1,0** | |
| Acteur principal | **0,7** | les 8 premiers du générique |
| Scénariste | **0,6** | |
| Sorte (film / série) | **0,6** | plus fort : on propose plutôt des films à qui regarde des films |
| Mot-clé TMDb | **0,5** | « voyage dans le temps », « samouraï »… |
| Décennie de sortie | **0,5** | |
| Studio | **0,35** | les 3 premiers |
| Langue d'origine, pays de production | **0** | facultatifs, coupés par défaut (non évalués) |

Ce poids de base est multiplié par la **rareté** de la caractéristique dans la bibliothèque (TF-IDF : `ln((n + 1) / (d + 0,5))`, n titres, d titres qui l'ont). Un réalisateur présent dans 3 titres pèse beaucoup plus que « Drame », présent dans la moitié. Variante BM25 réglable, qui atténue les titres très décrits.

Le vecteur est ensuite normé : la ressemblance de deux titres est le **cosinus** de leurs vecteurs (0 = rien en commun, 1 = identiques).

Pour aller vite, les produits scalaires entre tous les titres sont précalculés (dans une limite de mémoire ; au-delà, calcul direct).

## 2. Le goût contre un titre

À partir des vecteurs, trois mesures pour chaque candidat :

- **Goûts d'ensemble** : ressemblance au **profil** du compte (moyenne pondérée de ses titres aimés, moins ses rejets). Fait remonter ce qui colle à ses goûts dominants.
- **Titre aimé le plus proche** : la plus forte ressemblance à **un** titre aimé, pondérée par l'amour porté à ce titre. Fait remonter ce qui prolonge un goût précis, même mineur : un seul Miyazaki vu et aimé suffit.
- **Écart aux abandons** : la plus forte ressemblance à un titre rejeté. Retirée du goût : ce qui ressemble à un abandon descend.

## 3. « Vus ensemble » dans le foyer

Deux titres sont liés quand les **mêmes comptes** les ont aimés tous les deux (filtrage collaboratif article à article) :

`lien(i, j) = comptes qui aiment i et j / (√(comptes qui aiment i × comptes qui aiment j) + 10)`

- Le **+10** (rétrécissement, Ferrari Dacrema et al., 2019) freine les liens portés par peu de spectateurs : une seule personne qui regarde tout ne relie pas tous les titres entre eux.
- Il faut au moins **2 comptes** en commun pour un lien.
- Le score d'un candidat est la somme de ses liens aux titres aimés du compte, pondérée par leur signal.

Sur un petit foyer, ce signal est faible (poids 0,3) ; le contenu fait l'essentiel.

## 4. Et TMDb ?

Les recommandations TMDb, apprises de tous ses utilisateurs, complètent ce qu'un foyer de quelques comptes ne peut pas apprendre seul. Elles entrent comme **bonus réservé** (« accord TMDb », voir [Le score](Le-score-fr)) et comme source du [mode étendu](Mode-etendu-fr), pas dans la ressemblance elle-même.

→ Suite : [Le score](Le-score-fr)
