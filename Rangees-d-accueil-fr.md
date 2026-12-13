*[English](Home-rows) · Français · [Accueil](Accueil-fr)*

# Rangées d'accueil

Avec le plugin [Home Screen Sections](https://github.com/IAmParadox27/jellyfin-plugin-home-sections) (HSS), Reco+ remplit plusieurs rangées d'accueil. Quelles rangées afficher, dans quel ordre et pour quels comptes se règle dans HSS ; Reco+ décide de leur **contenu**.

## 1. Chaque rangée est une section

Depuis la 1.5.0, chaque rangée d'accueil est une **section** ordinaire : une carte par section dans l'onglet Accueil, toutes avec les mêmes réglages possibles (seules leurs valeurs diffèrent). Les rangées des versions précédentes sont simplement les sections créées par défaut, avec leurs anciens identifiants : le tableau de HSS et le choix propre de chaque compte ne bougent pas à la mise à jour.

| Section par défaut | Source | Ce qu'elle cherche |
|---|---|---|
| **Pour toi** | classement du compte, épinglés en tête | la tête du classement du compte : titres en tête, puis ses meilleurs titres |
| **Tendances**, **Les plus populaires de tous les temps**, **Les mieux notés de tous les temps** (à partir de 1.7.0), **Nouvelles sorties**, **À venir** (avec Seerr) | liste du moment (TMDb) | les listes de TMDb, ordonnées selon un mélange réglable de l'ordre TMDb et du goût du compte (voir plus bas) |
| **Récemment ajoutés pour toi** (« Nouveautés pour toi » avant 1.8.0) | titres ajoutés récemment à la bibliothèque, quelle que soit leur date de sortie (les films sortis récemment : « Nouvelles sorties ») | les titres arrivés récemment **et** dans le premier quart du compte par goût : un mois calme ne la remplit pas de n'importe quoi |
| **Parce que tu as aimé X** (1 à 3) | classement du compte, ancrée | autour d'un titre que le compte a regardé et aimé (les plus aimés et récents d'abord, jamais deux de la même saga) : les titres qui lui ressemblent le plus. Moins de 6 titres proches : le titre aimé suivant |
| **Films pour toi**, **Séries pour toi** | classement du compte | la suite du classement, séparée par défaut (réunie : « Encore pour toi ») |

**Cartes repliées.** Chaque carte tient sur une ligne : interrupteur, titre et un résumé (source, sortes, contenu ; pour une section ancrée, les titres aimés qu'elle prend : n° 1, 2, 3…, ou n° 1 à 3 pour une section de trois rangées). Un clic la déplie ; le navigateur se souvient des cartes ouvertes. Dépliée, chaque groupe de réglages (source, films ou séries, affichage, ordre, filtres, titres hors bibliothèque) a son cadre, et ce qui va ensemble a le sien : composition du haut de liste, ancrage, années et note, seuils TMDb, et pour chaque filtre ses champs « inclure » et « exclure » côte à côte. En bas, une ligne discrète dit combien de réglages les niveaux avancé et expert ajoutent.

**Modifier plusieurs sections.** Le bouton « Modifier plusieurs sections » change les cartes en une simple liste à cocher : chaque carte n'est plus qu'une case au nom de la section, avec son résumé (« coupée » si elle l'est) ; ses outils (ordre, dupliquer, supprimer, déplier) reviennent à la fin du mode. Une case « Tout sélectionner » coche toutes les sections, ou aucune (à partir de 1.8.0 ; avant, des liens raccourcis). Dès deux sections cochées, un éditeur montre les réglages qu'elles ont toutes : la valeur commune, ou « valeurs différentes ». Chaque réglage dit s'il est « inchangé » ou « modifié » ; seul ce qui a changé est appliqué, à toutes, au clic sur « Appliquer » (puis Enregistrer), et « Appliquer » reste grisé tant que rien n'a changé. Quitter le mode avec des modifications non appliquées demande d'abord. Pour un filtre, j'ajoute ou je retire des valeurs sans effacer les autres ; une valeur que seules certaines sections ont est en pointillé. Les titres restent propres à chaque section.

**Plusieurs rangées d'une section ancrée** (à partir de 1.8.0). Une section ancrée a un réglage « Nombre de rangées » (de 1 à 5, 1 par défaut) : chaque rangée se construit autour du titre aimé suivant, au lieu de dupliquer la section. Une nouvelle installation a une seule section « Parce que tu as aimé… » de trois rangées ; une installation mise à jour garde ses trois sections.

**Ordre des cartes = priorité.** Quand un titre conviendrait à plusieurs sections, la carte la plus haute le prend ; les suivantes choisissent parmi ce qui reste. ↑ et ↓ sur chaque carte changent la priorité ; l'ordre d'affichage reste celui de HSS. Une section que HSS ne montre pas à un compte ne lui réserve rien.

**Reprises.** Par défaut, un titre n'apparaît que dans une rangée. Une section peut reprendre un titre déjà montré plus haut s'il fait partie de ses meilleurs (réglage « reprend des titres déjà montrés : parmi ses meilleurs N % », 0 % par défaut), jamais dans la rangée juste au-dessus, et jamais dans plus de rangées que « rangées au plus par titre » (réglages communs).

**Activer, couper, ajouter, dupliquer, supprimer.** Une section coupée n'existe plus sur l'accueil : ni calculée ni lue sur TMDb, elle disparaît de la liste de HSS au prochain redémarrage de Jellyfin (d'ici là elle est vide, donc masquée) ; ses réglages sont gardés. **Ajouter une section** depuis un modèle (un modèle vierge — le classement du compte, rien de particulier — puis un par sorte de section par défaut), **Dupliquer** une carte, en **Supprimer** une (elle sort aussi du tableau de HSS et du choix propre des comptes ; recréée plus tard, elle est de nouveau nouvelle), ou **Remettre les sections par défaut**. Une nouvelle section est cochée une fois dans le tableau de HSS et chez les comptes qui ont leur propre choix.

« Pour toi » aussi se coupe : elle ne réserve alors plus rien, et la suite du classement commence au premier titre du compte. Ses titres épinglés (nouveaux épisodes, volet suivant d'une saga, demande qui vient d'arriver) passent en tête des sections suivantes, dans leurs filtres.

## 2. Ce que chaque section peut régler

- **Source** : le classement du compte (tous ses titres possibles, du plus au moins à son goût), les nouveautés de la bibliothèque (arrivées depuis N jours, au besoin seulement celles du haut du classement), ou une liste du moment de TMDb (avec Seerr). Les réglages de la source sont juste sous elle : épinglés en tête, la liste et sa période, titres lus, sorties depuis, composition du haut de liste (plus bas).
- **Films, séries, les deux, ou deux rangées** (chaque moitié avec son titre).
- **Titre, taille, titres au minimum** (en dessous : rangée vide, donc masquée, sans rien réserver), **reprises**.
- **Ordre** : selon la source et les goûts, arrivés ou sortis récemment, mieux notés, ou hasard du jour ; **part des goûts** et **renouvellement chaque jour** pour une liste du moment ; **force de la diversité** de la section (à partir de 1.7.0, voir ci-dessous).
- **Déjà vu et sagas** (à partir de 1.8.0, chaque section le sien ; une mise à jour a gardé dans chaque section la valeur du réglage commun d'avant) :
  - **proposer aussi ce que le compte a déjà marqué** (noté ou mis en favori sans l'avoir lu ici ; coupé par défaut) ;
  - **la règle de saga** (un volet par saga, le premier pas encore vu ; activée par défaut) : coupée dans « Nouvelles sorties », le nouveau volet d'une saga apparaît même quand les précédents n'ont pas été vus ;
  - **proposer aussi un titre vu il y a très longtemps** et son nombre d'années (une liste du moment seulement ; coupé par défaut, 3 ans) ;
  - **autre version d'un titre déjà vu** (expérimental) : un remake, un reboot ou une nouvelle adaptation d'un titre que le compte a vu (même titre, autre année, un scénariste ou créateur en commun ou le mot-clé TMDb « remake » ou « reboot » ; une suite n'en est pas une) descend dans la rangée de la part choisie, 100 % l'écarte ; **sauf si mieux notée ou plus populaire** que la version vue (activé par défaut). 0 % par défaut : rien ne change.
- **Ancrage** (plus bas), **filtres** (plus bas).
- **Hors bibliothèque** : contenu (bibliothèque, hors bibliothèque, ou mélange), façon de mélanger (un toutes les N cartes, ou libre selon le classement commun du moteur, avec un minimum, un maximum et des places « découverte »), votes TMDb minimum **pour les films et pour les séries** (deux valeurs visibles ; par défaut, celle des séries est le quart de celle des films, TMDb comptant environ quatre fois moins de votes pour les séries), note TMDb fiable, popularité TMDb (listes du moment), goût minimal.

## 3. Ancrage : « Parce que tu as aimé X »

« Parce que tu as aimé » n'est pas une source mais un réglage de n'importe quelle section : **ancrée sur un titre aimé du compte**. Les sections ancrées prennent les titres aimés dans l'ordre des cartes (la première reçoit le plus marquant), jamais le même ni deux d'une même saga ; une section dont le titre aimé n'a pas assez de titres proches passe au suivant. **Part de la ressemblance** (70 % par défaut) : ressemblance au titre aimé face au goût du compte. Les trois sections « Parce que tu as aimé » par défaut sont des sections du classement ancrées ainsi, calculées exactement comme avant la 1.5.0. Une section ancrée sur une autre source (liste du moment, nouveautés) prend les titres de cette source qui ressemblent le plus au titre aimé ; cette règle simple sera mesurée plus tard.

## 4. Haut de liste (source « classement du compte »)

Sous la source « classement du compte », chaque section règle la composition de son haut de liste :

- **Hasard du jour** (0 % par défaut) : une part du haut de liste tirée au hasard parmi tout ce qui peut être proposé, à des places tirées au hasard. Le tirage change chaque jour et reste le même dans la journée.
- **Films au minimum** et **séries au minimum** : s'il en manque, les mieux classés remontent à la place des derniers de l'autre sorte.
- **Haut de liste** (titres) : le nombre de premiers titres concernés ; 0 = la taille de la section.

Sans effet dans une section ancrée ou rangée dans un autre ordre (elles réordonnent tous leurs titres). La liste présentée du compte (ce que « Pour toi » montre tel quel, et ce que lisent les suggestions) a la composition de la première section active qu'elle concerne (« Pour toi » par défaut) ; elle ordonne aussi les nouveautés. Une section du classement d'une autre composition a sa propre liste présentée. Avant la 1.5.0, c'était un réglage commun de l'onglet Listes : à la mise à jour, ses valeurs sont recopiées dans chaque section du classement, l'accueil ne change donc pas.

## 5. Filtres

Chaque filtre de liste d'une section — **genres**, **étiquettes et mots-clés** (toujours deux filtres distincts), bibliothèques Jellyfin, personnes, studios ou chaînes, pays de production, langue originale — a deux champs : **Inclure (au moins un)** et **Exclure** ; tous deux vides, rien n'est filtré. S'y ajoutent les années et la note du public minimale. Un champ prend plusieurs valeurs : tapez pour chercher parmi les valeurs de votre bibliothèque, Entrée (ou un clic sur une proposition) en ajoute une, × la retire, Retour arrière dans le champ vide retire la dernière ; une valeur que la bibliothèque n'a pas encore est gardée telle quelle. Les titres hors bibliothèque passent les mêmes filtres.

**Réglages communs** (en haut de l'onglet Accueil), en plus des filtres de chaque section : **genres exclus partout** et **étiquettes et mots-clés exclus partout**, note du public et année minimales. C'est le seul moyen de filtrer ce qui ne lit aucune section : « Plus comme ceci » et les titres épinglés (nouveaux épisodes, volet suivant d'une saga). La diversité s'y règle aussi ; à partir de 1.8.0, ce qu'on fait des titres déjà vus se règle dans chaque section (ci-dessous).

**Diversité dans chaque section** (à partir de 1.7.0, réglage commun, coupé par défaut). Par défaut, la diversité (qui recule un titre trop proche de ceux placés au-dessus) est calculée une fois, sur la liste entière du compte : une section filtrée hérite d'un ordre où un titre a pu reculer pour sa ressemblance avec des titres qu'elle ne montrera jamais. Allumée, chaque section rangée par le goût (classement ou nouveautés, ni ancrée ni liste du moment) applique la diversité à ses propres titres, après ses filtres, à sa propre force (« force de la diversité » de la section, 100 % = celle des réglages communs, 0 = ordre pur des goûts). Mesuré sur le banc (23 comptes, deux sections par genre ajoutées) : écarts petits et dans les deux sens (suite du classement en films 29 % → 31 % dans les goûts, séries 25 % → 24 %, section Drame 23 % → 21 %, titres gardés de côté retrouvés sur l'accueil 44 % → 46 %), d'où « coupée » par défaut.

## 6. Ce que Reco+ remplit dans Jellyfin

En haut de l'onglet Accueil, une petite carte par usage, avec seulement ses propres réglages :

- **Suggestions** (bandeaux comme Media Bar Enhanced, certaines applications) : la section lue (« Pour toi » par défaut), les sections ancrées à tour de rôle, ou Jellyfin ; demande arrivée en tête ou non. Titres de la bibliothèque seulement.
- **Recommandations de films** (l'onglet Suggestions des films, Media Bar Enhanced) : les catégories « Parce que tu as aimé » (par défaut), une catégorie par section ancrée, une section, ou Jellyfin ; demande arrivée en tête ou non. Films de la bibliothèque seulement.
- **Plus comme ceci** : activé ou non, et à quel point il suit les goûts du compte. Il ne lit aucune section.

Un usage garde les filtres et l'ordre de la section qu'il lit ; cette section est calculée pour lui seul, comme si elle était la seule rangée, même coupée sur l'accueil. En tête : avec une section qui porte les épinglés, les épinglés comme sur l'accueil ; avec une autre section, seulement la demande qui vient d'arriver (un nouvel épisode ne passe pas les filtres d'une section qui ne l'a pas choisi). **Section supprimée** : l'usage revient à Jellyfin, et sa carte le dit.

## 7. Films, séries, ou les deux

Chaque section se règle en films et séries, films seulement, séries seulement, ou **en deux rangées** (chacune son titre). À l'enregistrement, Reco+ met à jour l'accueil HSS de chaque compte : là où la rangée était montrée, ses deux moitiés prennent sa place (et l'inverse quand on la réunit).

## 8. Listes du moment (avec Seerr)

À chaque calcul complet, Reco+ lit les listes TMDb dont ses sections ont besoin : tendances (de la semaine ou du jour), titres les plus votés de tous les temps, nouvelles sorties et prochaines sorties, films et séries (40 de chaque par défaut, plus avec le renouvellement, en cache 6 heures ; une même lecture sert à plusieurs sections). Les tendances suivent le moment ; « Les plus populaires de tous les temps » apporte des valeurs sûres que le compte n'a pas encore vues. Toutes les langues d'origine sont lues (une version précédente ne lisait que celle du serveur).

- Chaque compte n'y voit que ce qu'il n'a pas vu.
- Ordre : `0` = l'ordre TMDb, `1` = le goût du compte seul, entre les deux un mélange (« part des goûts »).
- **Renouvellement chaque jour** (0 à 1 ; 0,6 pour les plus populaires de tous les temps, 0,3 pour les autres) : chaque jour un nouveau tirage parmi les titres lus, les mieux placés sortant le plus souvent et ceux du fond de temps en temps ; la même liste toute la journée (le tirage dépend du jour, du compte et de la liste). 0 = ordre fixe.
- Un titre déjà vu n'y apparaît jamais, sauf avec l'option de la section « proposer aussi un titre vu il y a très longtemps » (coupée par défaut ; 3 ans) : vu jusqu'au bout, jamais abandonné ni masqué.
- Hors bibliothèque, seulement ce qui compte et convient au compte : popularité, votes et note TMDb minimums (Tendances : popularité TMDb 25 et note 6/10, sans minimum de votes — relevé de décembre 2026 : 9 titres du box-office sur 11 au lieu de 6, aucun titre sans public, alors que les votes écartaient les sorties de 1 à 3 mois et laissaient passer celles de la veille ; Les plus populaires de tous les temps : 1 000 et 250 votes, 6,5/10 ; un titre pas encore sorti n'entre que dans « À venir »), et un **goût minimal** (le titre doit se classer, pour ce compte, au moins aussi bien qu'une part réglable de sa bibliothèque). Ces valeurs viennent d'un relevé de 2 800 titres des listes de TMDb : un titre à quelques dizaines de votes est presque inconnu. « À venir » : pas encore sortis, donc ni votes ni note : les plus attendus (popularité TMDb 5 au moins) et le goût du compte.
- **Classement d'une liste** (à partir de 1.7.0, réglage de chaque section de liste) : « ordre de TMDb filtré par les seuils » (par défaut), ou « public et note mêlés » : chaque titre est classé par rapport aux autres titres lus de la même liste (rang de sa popularité et de sa note fiable, mêlés selon la « part de la note face au public », 40 %), et la meilleure part est gardée (« part gardée », 70 %), sans seuil fixe ; puis les goûts du compte, comme avant. Sur un premier relevé (décembre 2026), 10 titres du box-office sur 11 gardés contre 9 avec les seuils ; un second relevé décidera s'il devient le défaut. « À venir » se classe toujours par l'attente.
- **Confrontées aux vrais classements** (listes TMDb du 6 décembre 2026 comparées au box-office France et États-Unis, aux tops 10 de Netflix et Prime Video et à IMDb), elles ont changé en 1.7.0 :
  - **Tendances, séries** : la moitié étaient d'anciennes séries toujours consultées sur TMDb (Les Simpson, One Piece…), sur aucun classement réel. Une série dont la saison en cours a commencé il y a plus de 60 jours **recule** désormais (sa place compte double), sans être retirée ; c'est un réglage de chaque section de liste (« Séries reculées sans saison de moins de (jours) », 0 ailleurs). Le critère est le début de saison, pas le dernier épisode : une série diffusée chaque semaine depuis des années n'est pas une tendance pour autant.
  - **Note des titres neufs** : leurs premières notes sont souvent sévères ; la note minimale est abaissée d'au plus 0,5 le jour de la sortie, l'écart disparaissant en 30 jours (comme le minimum de votes). La n° 1 des tendances séries de la semaine (5,8 sur 52 votes) était écartée.
  - **Les plus populaires de tous les temps** : 80 titres par sorte au lieu de 40 (les 40 premiers sont presque tous vus par un grand spectateur, et s'arrêtent aux années 2008-2019), et une seconde lecture d'**animation et de familial** (même tri), mêlée à raison d'un titre pour deux : ni La Reine des neiges, ni Le Roi lion, ni Toy Story n'étaient parmi les 40 plus votés.
  - **Nouvelles sorties** : la liste générale (triée par popularité mondiale) ne contenait aucun des films français du box-office de la semaine ; une seconde lecture des sorties **dans la langue des pays des comptes** y est mêlée de la même façon (Seerr ne permet pas de demander un pays, seulement une langue originale ; elle s'ajoute, sans remplacer la liste générale).
- **Les mieux notés de tous les temps** (section par défaut à partir de 1.7.0) : les mieux notés de TMDb parmi les titres qui ont beaucoup de votes (5 000 pour un film, le quart pour une série, note 8 au moins), renouvelés chaque jour, un peu orientés par les goûts. Active sur une nouvelle installation ; ajoutée **coupée** lors d'une mise à jour (l'accueil ne change pas : je l'allume si je la veux).
- **Correction de l'époque** (à partir de 1.7.0, listes « de tous les temps », 50 % par défaut) : TMDb a surtout grandi après 2008, si bien qu'un classique a beaucoup moins de votes qu'un film récent de même renommée (parmi les 40 films les plus votés, aucun d'avant 1990 sauf Le Parrain). Chaque titre est donc comparé aux titres de son époque : pour chaque tranche de dates de sortie, Reco+ lit la médiane des votes de ses 20 titres les plus votés, interpolée en continu selon l'année ; les votes d'un titre sont divisés par (référence de son année / plus haute référence) ^ force. Seules les époques antérieures à la plus votée sont relevées : après elle, peu de votes veut dire « trop récent pour avoir fait ses preuves ». « Les plus populaires » se classe par ces votes corrigés ; « Les mieux notés » abaisse son minimum de votes du même facteur, époque par époque. Sur le test d'intégration, 12 hommes en colère, Les Temps modernes, Le Bon, la Brute et le Truand ou Le Tombeau des lucioles y entrent. Réglage de chaque section de liste (« Correction de l'époque », 0 = votes bruts, 100 % = chaque époque compte autant). Rien à voir avec la décennie dans les goûts : celle-ci fait remonter les époques que le compte regarde (poids « Décennie », onglet Moteur).
- La tendance entre aussi dans le **bonus de popularité** de toutes les sections (voir [Le score](Le-score-fr)).

**Nouvelles sorties** s'appuie peu sur le goût du compte (30 % par défaut) : elle montre ce qui vient de sortir **dans le pays du compte** (60 jours par défaut), en salle, en numérique ou à la télévision, films et séries, de la bibliothèque et de TMDb. Un titre sorti aux États-Unis mais pas encore en France n'est pas « nouveau » pour un compte français.

- **Pays de chaque compte** : choisi par moi (administrateur) pour tous, ou par chaque compte sur sa page Reco+ (Plugin Pages), ou détecté tout seul d'après le fuseau horaire du navigateur, les langues du navigateur et de l'interface Jellyfin, les langues de sous-titres habituelles, et un peu les langues audio (beaucoup regardent en VO) et la langue du serveur. Rien de trouvé : le pays de repli, sinon le pays des métadonnées du serveur, sinon les États-Unis. Aucune adresse IP n'est utilisée. Chaque indice vote pour un pays avec son poids, le plus fort l'emporte : fuseau horaire 3, langue du navigateur 2, langue de l'interface Jellyfin 2 (une langue sans pays, comme « fr », compte moitié), sous-titres 1, audio 0,5, serveur 0,5 ; les langues d'un même pays sont plafonnées ensemble à 2,5, pour qu'un Belge au navigateur en français de France reste en Belgique. À partir de 1.7.0, ces poids se règlent au niveau expert (onglet Général, « Détection du pays des comptes ») ; 0 ignore un indice.
- **International** : toutes les sorties comptent, à leur date principale. **Plusieurs pays** (par exemple `FR, BE, CH`) : la plus tôt d'entre eux.
- **Votes** : un film de quelques jours n'a presque pas encore de votes TMDb (9 en médiane pour les films de moins d'un mois, d'après un relevé de 2 800 titres). Le minimum de votes (100 pour un film et 25 pour une série par défaut, le quart le plus voté des films sortis depuis un à deux mois) monte sur les 30 premiers jours, et la note est pesée contre un a priori neutre (6,8, valant 10 votes) : 8/10 sur 3 votes ne passe pas devant 7,5/10 sur 400.
- Le pays fait aussi remonter un peu, dans toutes les sections, les titres d'origine familière (voir *Origine du titre* dans [Le score](Le-score-fr)).

## 9. Contenu de chaque section

Chaque section peut montrer la bibliothèque seule, des titres hors bibliothèque seuls (Seerr), ou les deux mélangés. Voir [Mode étendu](Mode-etendu-fr) pour la façon dont les titres hors bibliothèque sont trouvés et placés. Le serveur compose chaque rangée ; le script de l'accueil applique cette composition, et la rangée garde sa taille.

## 10. Pourquoi ce titre

Sur la fiche d'un titre ouvert **depuis une rangée Reco+**, une ligne grise discrète dit pourquoi il est proposé :

- « Parce que tu as aimé X » — X est toujours un titre regardé (film vu ou à moitié, au moins un épisode), jamais un simple favori ou une demande ; affiché seulement si les deux titres se ressemblent nettement (cosinus ≥ 0,12, mesuré sur de vraies métadonnées TMDb) ;
- « Suite de X », « Nouveaux épisodes », « En tendance cette semaine », « Ajouté récemment ».

Rien sur les cartes de l'accueil, rien quand le titre est ouvert d'ailleurs. **Aucune raison plutôt qu'une raison vague ou fausse.**

## 11. Sans Home Screen Sections

Les rangées n'existent pas ; Reco+ remplace quand même les suggestions de Jellyfin, « Plus comme ceci » et l'onglet Suggestions des films. Home Screen Sections est la vraie forme de l'accueil de Reco+ : sans lui (ou sans File Transformation, dont il a besoin), la page de configuration le dit en grand, en tête de chaque onglet, avec le dépôt où le trouver.

À défaut, la **rangée à part sans Home Screen Sections** (onglet Mode étendu, avec Seerr) ajoute une seule rangée de titres hors bibliothèque, sous la première de l'accueil : les titres trouvés selon les goûts du compte, à la taille de la section principale, sans ceux des listes du moment ni les autres sections. Elle défile comme les rangées de Jellyfin (flèches, molette) ; une affiche ouvre la page Seerr du titre si son adresse publique est réglée, sinon sa page TMDb. Depuis 1.7.0, elle est coupée sur une nouvelle installation ; une installation mise à jour la garde telle qu'elle était.

## 12. Applications TV

Les titres hors bibliothèque n'existent que dans le client web (ils sont ajoutés par le script). Les applications TV voient les rangées avec les titres de la bibliothèque seulement.

→ Suite : [Mode étendu](Mode-etendu-fr)
