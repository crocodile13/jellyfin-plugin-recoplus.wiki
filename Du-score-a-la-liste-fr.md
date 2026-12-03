*[English](From-score-to-list) · Français · [Accueil](Accueil-fr)*

# Du score à la liste

Trier par score ne suffit pas : cinq films du même genre d'affilée, le tome 4 d'une saga dont on n'a pas vu le 1, ou une liste identique chaque jour seraient de mauvaises recommandations. Le classement final ajoute ces règles, dans cet ordre.

## 1. Diversité (trois modes, réglages communs de l'onglet Accueil)

- **Personnalisée** (par défaut) : la liste est aussi variée que ce que le compte aime. Plusieurs forces de diversité (MMR, Carbonell & Goldstein 1998) sont essayées, et la liste gardée est celle dont la variété ressemble le plus à celle des titres aimés : un éclectique reçoit une liste variée, le fan d'un seul genre une liste resserrée.
- **Calibrée** (Steck, RecSys 2018) : la part de chaque genre dans la liste suit sa part dans l'historique (70 % de thrillers vus → environ 70 % proposés, pas 100 %).
- **Fixe** : la même force pour tous (réglage « Force de la diversité », 0,3 par défaut).

La force de la diversité : chaque titre placé est comparé à ceux déjà au-dessus, et perd une part de son score s'il leur ressemble trop. Coupée, c'est l'ordre pur des goûts ; plus forte, la liste varie davantage, quitte à faire monter des titres un peu moins dans les goûts.

## 2. Sagas

- **Un seul volet par saga**, et c'est le **premier pas encore vu** : jamais le tome 4 quand on n'a pas vu le 1. Vrai dans toutes les rangées, et pour les titres hors bibliothèque.
- Une saga est reconnue par trois indices : la collection TMDb du film, les collections de Jellyfin, et le nom (« Overlord » puis « Overlord: The Sacred Kingdom » : même langue d'origine, un studio ou un auteur en commun, et aucune collection TMDb qui dise le contraire). Un film qui prolonge une série vient après la série.
- Une collection Jellyfin qui mélange plusieurs collections TMDb (une filmographie, « Marvel ») ou qui dépasse 12 titres est un **regroupement thématique** : au plus deux entrées, jamais de « premier volet ».
- Une suite dont le début n'est pas dans la bibliothèque (mot-clé TMDb « sequel », sans saga connue) passe après tout le reste.

## 3. En tête : les nouveautés de ce que le compte suit

Pendant **45 jours** après leur arrivée, et au plus **3 titres**, avant le reste :

- les nouveaux épisodes ou la nouvelle saison d'une série vue sur ce serveur et presque rattrapée (aucun « j'aime » nécessaire, juste un signal positif) ;
- pour une série aimée mais pas vue ici : seulement des épisodes diffusés récemment ;
- le volet suivant d'une saga dont les précédents ont été vus.

Et avant tout, 3 jours par défaut : un titre que le compte a **demandé** et qui vient d'arriver dans la bibliothèque (en tête de « Pour toi », des suggestions lues par les bandeaux comme Media Bar Enhanced, ou des deux : réglable ; 0 = jamais). Ensuite il est classé comme n'importe quel titre. Un titre demandé pas encore arrivé, ou seulement mis en liste de suivi, n'est jamais en tête. Les filtres valables partout s'appliquent aussi (réglages communs de l'onglet Accueil).

## 4. Présentation

Appliqué après le classement, sans changer le goût :

- **Filtres valables partout** (réglages communs de l'onglet Accueil) : genres et étiquettes exclus partout, note minimale, année minimale. Un titre sans note ou sans année passe. Chaque section ajoute ses propres filtres (inclure et exclure, voir [Rangées d'accueil](Rangees-d-accueil-fr)).
- **Composition du haut de liste** (réglage de chaque section dont la source est le classement du compte ; la liste présentée a celle de la première section active, « Pour toi » par défaut) : **minimums** de films et de séries dans le haut de liste (s'il en manque, les mieux classés remontent à la place des derniers de l'autre sorte) et **hasard du jour** (0 % par défaut : une part du haut de liste tirée au hasard parmi tout ce qui est proposable, à des places tirées au hasard ; le tirage change chaque jour et reste le même dans la journée).
- Les titres déjà **marqués** (notés, favoris, demandés) ne sont pas proposés : ils sont connus (réglage pour les proposer quand même).

## 5. Où sert cette liste

- La rangée « Pour toi » et les autres [rangées d'accueil](Rangees-d-accueil-fr) ;
- `/Items/Suggestions` (chez Jellyfin : des titres au hasard), lu par certaines applications et par les bandeaux comme Media Bar Enhanced (avec son option « Personalized Recommendations ») ;
- les catégories « Parce que tu as regardé X » de l'onglet Suggestions des films (`/Movies/Recommendations`, lu aussi par Media Bar Enhanced), tirées de tout l'historique (Jellyfin : les 7 derniers films vus) ;
- pour ces deux usages, la section de l'accueil lue se choisit en haut de l'onglet Accueil, « Ce que Reco+ remplit » (voir [Rangées d'accueil](Rangees-d-accueil-fr)) ;
- « **Plus comme ceci** » sur une fiche : ressemblance de contenu au titre affiché, un peu du goût du compte (25 %), et le volet suivant d'une saga en premier.

→ Suite : [Rangées d'accueil](Rangees-d-accueil-fr)
