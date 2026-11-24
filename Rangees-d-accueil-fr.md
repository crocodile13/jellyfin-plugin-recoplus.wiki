*[English](Home-rows) · Français · [Accueil](Accueil-fr)*

# Rangées d'accueil

Avec le plugin [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) (HSS), Reco+ remplit plusieurs rangées d'accueil. Quelles rangées afficher, dans quel ordre et pour quels comptes se règle dans HSS ; Reco+ décide de leur **contenu**.

## 1. Les rangées, dans l'ordre de remplissage

| Rangée | Ce qu'elle cherche |
|---|---|
| **Pour toi** | la tête du classement du compte : titres en tête, puis ses meilleurs titres |
| **Tendances**, **Populaires**, **À venir** (avec Seerr) | les listes TMDb du moment, ordonnées selon un mélange réglable de l'ordre TMDb et du goût du compte (voir plus bas) |
| **Nouveautés pour toi** | les titres arrivés récemment **et** dans le premier quart du compte par goût : un mois calme ne la remplit pas de n'importe quoi |
| **Parce que tu as aimé X** (1 à 3) | autour d'un titre que le compte a regardé et aimé (les plus aimés et récents d'abord, jamais deux de la même saga) : les titres qui lui ressemblent le plus. Moins de 6 titres proches : la rangée est vide |
| **Films pour toi**, **Séries pour toi** | la suite du classement, séparée par défaut (réunie : « Plus pour toi ») |

**Jamais un titre dans deux rangées** : chaque rangée prend ses titres dans l'ordre de ce tableau, et seulement parmi les rangées que HSS montre au compte. Chaque rangée a la même taille (20 titres par défaut). Option avancée (coupée par défaut) : laisser revenir dans une autre rangée un titre qui fait partie des meilleurs pour la question de cette rangée.

## 2. Films, séries, ou les deux

Chaque rangée se règle en films et séries, films seulement, séries seulement, ou **en deux rangées** (chacune son titre). À l'enregistrement, Reco+ met à jour l'accueil HSS de chaque compte : là où la rangée était montrée, ses deux moitiés prennent sa place (et l'inverse quand on la réunit).

## 3. Listes du moment (avec Seerr)

À chaque calcul complet, Reco+ lit les tendances TMDb (de la semaine ou du jour), les titres populaires et les prochaines sorties, films et séries (40 de chaque, en cache 6 heures).

- Chaque compte n'y voit que ce qu'il n'a pas vu.
- Ordre : `0` = l'ordre TMDb, `1` = le goût du compte seul, entre les deux un mélange (réglage « part du goût dans l'ordre »).
- Hors bibliothèque, seulement ce qui compte et convient au compte : popularité et votes TMDb minimums, et un **goût minimal** (le titre doit se classer, pour ce compte, au moins aussi bien qu'une part réglable de sa bibliothèque). « À venir » : les plus attendus.
- La tendance entre aussi dans le **bonus de popularité** de toutes les rangées (voir [Le score](Le-score-fr)).

## 4. Contenu de chaque rangée

Chaque rangée peut montrer la bibliothèque seule, des titres hors bibliothèque seuls (Seerr), ou les deux mélangés. Voir [Mode étendu](Mode-etendu-fr) pour la façon dont les titres hors bibliothèque sont trouvés et placés. Le serveur compose chaque rangée ; le script de l'accueil applique cette composition, et la rangée garde sa taille.

## 5. Pourquoi ce titre

Sur la fiche d'un titre ouvert **depuis une rangée Reco+**, une ligne grise discrète dit pourquoi il est proposé :

- « Parce que tu as aimé X » — X est toujours un titre regardé (film vu ou à moitié, au moins un épisode), jamais un simple favori ou une demande ; affiché seulement si les deux titres se ressemblent nettement (cosinus ≥ 0,12, mesuré sur de vraies métadonnées TMDb) ;
- « Suite de X », « Nouveaux épisodes », « En tendance cette semaine », « Ajouté récemment ».

Rien sur les cartes de l'accueil, rien quand le titre est ouvert d'ailleurs. **Aucune raison plutôt qu'une raison vague ou fausse.**

## 6. Sans Home Screen Sections

Les rangées n'existent pas ; Reco+ remplace quand même les suggestions de Jellyfin, « Plus comme ceci » et l'onglet Suggestions des films. Les titres hors bibliothèque ont alors leur propre rangée, sous la première de l'accueil.

## 7. Applications TV

Les titres hors bibliothèque n'existent que dans le client web (ils sont ajoutés par le script). Les applications TV voient les rangées avec les titres de la bibliothèque seulement.

→ Suite : [Mode étendu](Mode-etendu-fr)
