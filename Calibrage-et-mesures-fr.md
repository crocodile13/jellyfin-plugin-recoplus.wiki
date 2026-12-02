*[English](Calibration-and-measurements) · Français · [Accueil](Accueil-fr)*

# Calibrage et mesures

## 1. La mesure : rejouer l'historique

Toute la question est : **quand un compte a commencé un nouveau titre, à quel rang ce titre figurait-il dans la liste calculée juste avant**, avec seulement ce qui était connu à ce moment-là ?

- **Rien du futur** : chaque cas ne voit que ce qui existait alors (un titre commencé avant mais fini après est « en cours » ; une demande compte à partir de sa date).
- Un titre demandé ou mis en liste de suivi avant d'être regardé **n'est pas un cas** : le compte l'a trouvé seul.
- **Gain de rang** `1 / log2(1 + rang)` sur **tous** les candidats, plutôt que « dans le top 10 ou non » : bien plus de puissance statistique pour le même historique.
- **Cas** : chaque titre commencé (date connue, hors marquages en masse) une fois que le compte en a adopté au moins 2 ; un titre commencé mais pas adopté compte à moitié. Chaque cas pèse selon l'historique déjà connu (`n / (n + 3)`), et les comptes sont équilibrés (`1/√cas`) : un gros spectateur ne décide pas seul.

## 2. Le calibrage (onglet Calibrage)

Il cherche des réglages du moteur qui feraient mieux sur **votre** historique. Rien n'est appliqué sans votre clic ; les réglages précédents sont gardés pour revenir en arrière.

| Méthode | Principe | Historique nécessaire |
|---|---|---|
| **Modèle de choix appris** (par défaut) | à chaque cas, le compte a choisi un titre parmi tous ceux proposables : les 10 poids du score qui rendent ces choix les plus probables sont appris d'un coup (logit conditionnel), en restant près des réglages actuels faute de preuve | ~10 cas par poids ; environ une minute |
| **Recherche par curseurs** | un réglage à la fois, plus de 30 réglages (contenu et signaux compris) : grille de 5 points puis affinage ; un changement n'est gardé que s'il améliore l'ensemble **et** ne perd sur aucune moitié des comptes | ~20 cas par réglage ; jusqu'à une heure |
| **Réseau de neurones** (expérimental) | petite correction non linéaire (10 → 8 → 1, 96 paramètres) ajoutée au score, ramenée vers zéro sans preuve | ~10 cas par paramètre |
| **Automatique** | toutes, et garde celle qui se généralise le mieux | long |

### Ne pas se tromper soi-même

- **Validation croisée par comptes** : chaque méthode est refaite sans un groupe de comptes et mesurée sur ce groupe, pour chaque groupe (√comptes groupes, entre 2 et 10).
- **Jusqu'où bouger** : chaque méthode donne un chemin qui s'éloigne des réglages actuels ; on garde le point le plus court qui fait presque aussi bien que le meilleur (règle « une erreur type ») : sans preuve nette, on bouge moins.
- **Gain honnête** : le point du chemin et la méthode étant choisis sur ces mêmes mesures, le gain du gagnant serait flatteur (le meilleur de plusieurs tirages bruités). Le choix complet est donc refait sans chaque groupe de comptes et jugé sur lui.
- **Recommandé** seulement si ce gain est sûr (intervalle de confiance à 95 %, par tirage de comptes, au-dessus de zéro) et d'au moins **1 %**.
- Moins de **50 cas** exploitables : rien n'est proposé.

## 3. Ce qui a été mesuré

**Sur un vrai serveur** (126 cas sur 11 comptes) — titre adopté dans le top 10 :

| Méthode | Top 10 |
|---|---|
| Hasard (`/Items/Suggestions` de Jellyfin) | 2 % |
| Recommandations de Jellyfin 12 (réplique fidèle) | 11 % |
| **Reco+ (réglages par défaut)** | **18–19 %** |

L'intervalle de confiance à 95 % du gain va de 0 à +13 points : Reco+ ne fait pas moins bien, mais avec si peu d'historique l'ampleur reste incertaine. Une variante sans garde-fou atteignait 32 %, uniquement en recommandant les nouveautés à tout le monde : écartée.

**Choix de conception mesurés** (calibrage, validation croisée) : diversité personnalisée +0,8 % (devenue le défaut) ; poids des séries au temps regardé équivalent au nombre d'épisodes ; heure de la journée −0,7 à −3,8 % (coupée) ; goût du moment sans effet (coupé) ; **résumés des titres** comme contenu supplémentaire (mots de chaque synopsis TMDb, mesurés sur le banc à plusieurs poids) : aucun gain — titres mis de côté retrouvés dans le top 10 de 25,8 % à 24,2 % avec un poids faible et 18,2 % avec un poids fort, les mots-clés TMDb disant déjà ce que dit le résumé ; écarté ; recherche par curseurs : +16 % sur l'historique qui sert à régler, mais **pire** sur les comptes inconnus — le sur-apprentissage que la validation croisée rend visible.

**Banc d'intégration** (CI) : un vrai Jellyfin (la plus récente version prise en charge, 12.4 aujourd'hui) avec ~380 vrais titres répartis en 14 univers (Ghibli, polar, horreur…), 30 comptes simulés avec des titres mis de côté, et un vrai Seerr. Chaque modification du moteur est comparée sur ce banc avant d'être livrée : titres mis de côté retrouvés, part des rangées dans les goûts du compte, pertinence de chaque rangée relue à la main. Mesure de la 1.4.0 (1ᵉʳ décembre 2026, comptes simulés) : les titres mis de côté sont retrouvés dans le top 20 pour **36 %** d'entre eux (8 % en proposant simplement ce que regarde le foyer), dans le top 10 pour **23 %** (2 %) ; le calibrage y recommande +5,7 % (intervalle de confiance à 95 % : 3,8 à 7,9 %) ; premier calcul complet : 258 s, 511 Mio de mémoire.

## 4. L'effet sur votre serveur (onglet État)

Chaque calcul note, par compte, les titres de la bibliothèque proposés dans ses rangées (rangée et place la première fois). L'historique dit ensuite ce qu'il en advient : part **commencée sous 7 jours**, **finie sous 30 jours**, par rangée et par place, et part des titres commencés ces 30 derniers jours qui avaient été proposés peu avant. Rien n'est demandé aux comptes.

→ Suite : [Calcul et robustesse](Calcul-et-robustesse-fr)
