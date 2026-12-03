*[English](From-viewing-to-taste) · Français · [Accueil](Accueil-fr)*

# Du visionnage au goût

Chaque titre qu'un compte a touché reçoit un **signal** : un nombre positif (aimé), nul (neutre, en cours) ou négatif (abandonné, rejeté). Le goût du compte est fait de ces signaux.

## 1. Le signal de base

**Film**

| Situation | Signal |
|---|---|
| vu en entier, ou regardé à **70 %** ou plus | **1** |
| regardé à moins de **5 %** (zapping) | 0 |
| entre 5 % et 70 %, dernière lecture il y a moins de **30 jours** | 0 (en cours : on peut regarder un film en deux fois) |
| entre 5 % et 70 %, rien depuis 30 jours | **−0,5** (abandon) |

**Série**

- Abandon (**−0,5**) : au plus **2 épisodes** vus, moins de **10 %** de la série, une série d'au moins **6 épisodes**, et rien depuis 30 jours. Une mini-série de 3 épisodes n'est pas « abandonnée » après 2.
- Sinon, le poids suit le **temps réellement regardé** : `min(1, ln(1 + heures) / ln(1 + 7,5))`. Il atteint 1 vers 7 h 30 de visionnage ; 150 épisodes de 15 min pèsent moins que 150 de 45 min (durée inconnue : 45 min par épisode).

## 2. Ce que le compte a dit explicitement

Appliqué dans cet ordre, au-dessus du signal de base :

1. **Masqué partout** dans Jellyfin Enhanced (« pas intéressé ») : **−1**, quoi qu'il arrive. Le titre n'est plus jamais proposé, et ce qui lui ressemble descend.
2. **Favori** : `max(signal, 0) + part`. La série entière compte pour 1, une saison pour **0,6**, des épisodes pour **0,3** (atteint à 3 épisodes) — aimer un épisode n'est pas aimer la série.
3. **Revu** (facultatif, coupé par défaut) : un film revu ou des épisodes revus renforcent un titre aimé ; ne rattrape jamais un abandon.
4. **Note** (avis Jellyfin Enhanced, ramené entre −1 et +1 ; note ou pouce de Jellyfin) : elle l'emporte dans les deux sens. Une bonne note rend aimé même un titre arrêté ; une mauvaise rend rejeté même un titre vu.

Un « J'aime » sur un titre de la **liste de suivi** non encore vu est une envie de voir, pas un avis (Seerr et Jellyfin Enhanced recopient la liste de suivi en « J'aime »). Une fois le titre vu, un « J'aime » laissé en place compte comme un avis.

## 3. Aimé sans être vu ici

Un titre aimé (pouce, favori) mais jamais lu sur ce serveur — vu ailleurs, ou clic par erreur — compte comme goût à **mi-poids** (×0,5), sans date donc sans vieillissement : il oriente sans dominer.

## 4. Demandes et listes de suivi (Seerr)

Un titre **demandé** et jamais commencé est une intention déclarée, de **court terme** :

- poids **0,6** (liste de suivi : **0,4**), divisé par deux tous les **21 jours**, ignoré après **90 jours** ;
- dès que le titre est regardé, c'est ce visionnage qui compte à la place ;
- il nourrit le goût, mais **ne pousse jamais son propre titre** : voir [Le score](Le-score-fr#5-titres-demandés).

## 5. Le temps qui passe

Un signal positif vieillit : il est multiplié par `½^(âge / 90 jours)` (demi-vie de 90 jours, valeur MovieLens rapportée par Larrain, Parra et al., RecSys 2015), sans jamais descendre sous **0,25**. Un titre vu il y a longtemps compte encore, mais moins. Un titre à date inconnue (marquage en masse) compte directement pour 0,25.

Variante « puissance » (réglable) : `1 / (1 + âge / 90)`, qui garde une plus longue traîne.

Les signaux **négatifs** ne vieillissent pas : un abandon reste un abandon.

## 6. Du signal au goût

Le goût d'un compte, c'est :

- la liste de ses **titres aimés** (signal > 0) et de leur poids ;
- la liste de ses **titres rejetés** (signal < 0) ;
- un **profil** : la moyenne pondérée des vecteurs de contenu des titres aimés, moins celle des titres rejetés (×0,6) — voir [Ressemblance entre titres](Ressemblance-entre-titres-fr) ;
- en option (coupé par défaut) : un **goût du moment** (les 5 derniers titres aimés) et un goût par **heure de la journée** (nuit 0-6 h, matin 6-12 h, après-midi 12-18 h, soirée 18-24 h, dans le fuseau du serveur ou celui réglé dans l'onglet Général) : une liste est alors calculée par tranche et servie selon l'heure.

→ Suite : [Ressemblance entre titres](Ressemblance-entre-titres-fr)
