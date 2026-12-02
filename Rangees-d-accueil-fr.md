*[English](Home-rows) · Français · [Accueil](Accueil-fr)*

# Rangées d'accueil

Avec le plugin [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) (HSS), Reco+ remplit plusieurs rangées d'accueil. Quelles rangées afficher, dans quel ordre et pour quels comptes se règle dans HSS ; Reco+ décide de leur **contenu**.

## 1. Les rangées, dans l'ordre de remplissage

| Rangée | Ce qu'elle cherche |
|---|---|
| **Pour toi** | la tête du classement du compte : titres en tête, puis ses meilleurs titres |
| **Tendances**, **Les plus populaires de tous les temps**, **Nouvelles sorties**, **À venir** (avec Seerr) | les listes TMDb du moment, ordonnées selon un mélange réglable de l'ordre TMDb et du goût du compte (voir plus bas) |
| **Nouveautés pour toi** | les titres arrivés récemment **et** dans le premier quart du compte par goût : un mois calme ne la remplit pas de n'importe quoi |
| **Parce que tu as aimé X** (1 à 3) | autour d'un titre que le compte a regardé et aimé (les plus aimés et récents d'abord, jamais deux de la même saga) : les titres qui lui ressemblent le plus. Moins de 6 titres proches : la rangée est vide |
| **Films pour toi**, **Séries pour toi** | la suite du classement, séparée par défaut (réunie : « Encore pour toi ») |

**Jamais un titre dans deux rangées** : chaque rangée prend ses titres dans l'ordre de ce tableau, et seulement parmi les rangées que HSS montre au compte. Chaque rangée a la même taille (20 titres par défaut). Option avancée (coupée par défaut) : laisser revenir dans une autre rangée un titre qui fait partie des meilleurs pour la question de cette rangée.

**Couper une rangée** (case en tête de sa ligne, onglet Accueil) : elle n'existe plus. Elle n'est ni calculée ni lue sur TMDb (sauf les tendances quand elles entrent dans la popularité), ses titres vont aux rangées suivantes, et elle disparaît de la liste de HSS au prochain redémarrage de Jellyfin (d'ici là elle est vide, donc masquée). Ses réglages, dans Reco+ comme dans HSS, sont gardés pour son retour. « Pour toi » aussi se coupe : masquée ou coupée, elle ne réserve plus ses titres, la suite du classement commence au premier titre du compte. Ses titres épinglés (nouveaux épisodes, volet suivant d'une saga, demande qui vient d'arriver) passent alors en tête des rangées suivantes, dans leurs filtres.

**Suggestions et bandeaux** (Media Bar Enhanced…) : ils lisent la section choisie dans l'onglet Général (par défaut « Pour toi » pour les suggestions, les catégories « Parce que tu as aimé » pour l'onglet Suggestions des films), ou Jellyfin. Cette section est calculée pour eux seuls, comme si elle était la seule rangée, même coupée sur l'accueil : uniquement des titres de la bibliothèque. En tête : avec « Pour toi » et les catégories « Parce que tu as aimé », les nouveaux épisodes, le volet suivant d'une saga et la demande qui vient d'arriver, comme sur l'accueil ; avec une autre section, seulement la demande qui vient d'arriver (un nouvel épisode ne passe pas les filtres d'une section qui ne l'a pas choisi).

## 2. Sections personnalisées et ordre de priorité

**Ajouter une section** (onglet Accueil) : une section entièrement à votre goût, qui rejoint les rangées de HSS comme les autres (cochée une fois dans son tableau et chez les comptes qui ont leur propre choix ; supprimée, elle en sort). Les rangées ci-dessus en sont des versions préréglées.

- **D'où viennent ses titres** : le classement du compte (tous ses titres possibles, du plus au moins à son goût), les nouveautés de la bibliothèque (arrivées depuis N jours), ou une liste du moment (avec Seerr).
- **Films, séries, les deux, ou deux rangées** ; **contenu** : bibliothèque, hors bibliothèque (mêmes filtres), ou mélange.
- **Filtres** : genres (au moins un), genres exclus, bibliothèques Jellyfin, années, note du public minimale, pays de production, langue originale, studios ou chaînes, personnes, étiquettes ou mots-clés. Les valeurs de votre bibliothèque sont proposées.
- **Ordre** : goût du compte, arrivés ou sortis récemment, mieux notés, ou hasard du jour ; **taille** propre ou celle des rangées.

**Ordre de priorité** : quand un titre conviendrait à plusieurs sections, la première de la liste le prend, les suivantes choisissent parmi ce qui reste. Par défaut, l'ordre ci-dessus, vos sections juste avant la suite du classement. L'ordre d'affichage, lui, reste celui de HSS.

Les suggestions et les recommandations de films (onglet Général) peuvent lire une section personnalisée comme une rangée préréglée.

## 3. Films, séries, ou les deux

Chaque rangée se règle en films et séries, films seulement, séries seulement, ou **en deux rangées** (chacune son titre). À l'enregistrement, Reco+ met à jour l'accueil HSS de chaque compte : là où la rangée était montrée, ses deux moitiés prennent sa place (et l'inverse quand on la réunit).

## 4. Listes du moment (avec Seerr)

À chaque calcul complet, Reco+ lit les tendances TMDb (de la semaine ou du jour), les titres les plus votés de tous les temps, les nouvelles sorties et les prochaines sorties, films et séries (40 de chaque, plus avec le renouvellement, en cache 6 heures). Les tendances suivent le moment ; « Les plus populaires de tous les temps » apporte des valeurs sûres que le compte n'a pas encore vues. Toutes les langues d'origine sont lues (une version précédente ne lisait que celle du serveur).

- Chaque compte n'y voit que ce qu'il n'a pas vu.
- Ordre : `0` = l'ordre TMDb, `1` = le goût du compte seul, entre les deux un mélange (réglage « part du goût dans l'ordre »).
- **Renouvellement chaque jour** (0 à 1, par liste ; 0,6 pour les plus populaires de tous les temps, 0,3 pour les autres) : chaque jour un nouveau tirage parmi les titres lus, les mieux placés sortant le plus souvent et ceux du fond de temps en temps ; la même liste toute la journée (le tirage dépend du jour, du compte et de la rangée). 0 = ordre fixe.
- Un titre déjà vu n'y apparaît jamais, sauf avec l'option « proposer aussi un titre vu il y a très longtemps » (coupée par défaut ; 3 ans) : vu jusqu'au bout, jamais abandonné ni masqué.
- Hors bibliothèque, seulement ce qui compte et convient au compte : votes et note TMDb minimums (Tendances : 300 votes et 6/10 ; Les plus populaires de tous les temps : 1 000 votes et 6,5/10), et un **goût minimal** (le titre doit se classer, pour ce compte, au moins aussi bien qu'une part réglable de sa bibliothèque). Ces valeurs viennent d'un relevé de 2 800 titres des listes de TMDb : un titre à quelques dizaines de votes est presque inconnu. Une **série** n'en demande que le quart (TMDb compte environ quatre fois moins de votes pour les séries). « À venir » : pas encore sortis, donc ni votes ni note : les plus attendus (popularité TMDb) et le goût du compte.
- La tendance entre aussi dans le **bonus de popularité** de toutes les rangées (voir [Le score](Le-score-fr)).

**Nouvelles sorties** s'appuie peu sur le goût du compte (30 % par défaut) : elle montre ce qui vient de sortir **dans le pays du compte** (60 jours par défaut), en salle, en numérique ou à la télévision, films et séries, de la bibliothèque et de TMDb. Un titre sorti aux États-Unis mais pas encore en France n'est pas « nouveau » pour un compte français.

- **Pays de chaque compte** : choisi par moi (administrateur) pour tous, ou par chaque compte sur sa page Reco+ (Plugin Pages), ou détecté tout seul d'après le fuseau horaire du navigateur, les langues du navigateur et de l'interface Jellyfin, les langues de sous-titres habituelles, et un peu les langues audio (beaucoup regardent en VO) et la langue du serveur. Rien de trouvé : le pays de repli, sinon le pays des métadonnées du serveur, sinon les États-Unis. Aucune adresse IP n'est utilisée.
- **International** : toutes les sorties comptent, à leur date principale. **Plusieurs pays** (par exemple `FR, BE, CH`) : la plus tôt d'entre eux.
- **Votes** : un film de quelques jours n'a presque pas encore de votes TMDb (9 en médiane pour les films de moins d'un mois, d'après un relevé de 2 800 titres). Le minimum de votes (100 par défaut, le quart le plus voté des films sortis depuis un à deux mois ; le quart pour une série) monte sur les 30 premiers jours, et la note est pesée contre un a priori neutre (6,8, valant 10 votes) : 8/10 sur 3 votes ne passe pas devant 7,5/10 sur 400.
- Le pays fait aussi remonter un peu, dans toutes les rangées, les titres d'origine familière (voir *Origine du titre* dans [Le score](Le-score-fr)).

## 5. Contenu de chaque rangée

Chaque rangée peut montrer la bibliothèque seule, des titres hors bibliothèque seuls (Seerr), ou les deux mélangés. Voir [Mode étendu](Mode-etendu-fr) pour la façon dont les titres hors bibliothèque sont trouvés et placés. Le serveur compose chaque rangée ; le script de l'accueil applique cette composition, et la rangée garde sa taille.

## 6. Pourquoi ce titre

Sur la fiche d'un titre ouvert **depuis une rangée Reco+**, une ligne grise discrète dit pourquoi il est proposé :

- « Parce que tu as aimé X » — X est toujours un titre regardé (film vu ou à moitié, au moins un épisode), jamais un simple favori ou une demande ; affiché seulement si les deux titres se ressemblent nettement (cosinus ≥ 0,12, mesuré sur de vraies métadonnées TMDb) ;
- « Suite de X », « Nouveaux épisodes », « En tendance cette semaine », « Ajouté récemment ».

Rien sur les cartes de l'accueil, rien quand le titre est ouvert d'ailleurs. **Aucune raison plutôt qu'une raison vague ou fausse.**

## 7. Sans Home Screen Sections

Les rangées n'existent pas ; Reco+ remplace quand même les suggestions de Jellyfin, « Plus comme ceci » et l'onglet Suggestions des films. Les titres hors bibliothèque ont alors leur propre rangée, sous la première de l'accueil.

## 8. Applications TV

Les titres hors bibliothèque n'existent que dans le client web (ils sont ajoutés par le script). Les applications TV voient les rangées avec les titres de la bibliothèque seulement.

→ Suite : [Mode étendu](Mode-etendu-fr)
