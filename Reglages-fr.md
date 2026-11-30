*[English](Settings) · Français · [Accueil](Accueil-fr)*

# Réglages

Tableau de bord → Extensions → Reco+. La page est organisée en onglets :

| Onglet | Contenu |
|---|---|
| État | vérifications de compatibilité, dernier calcul, comptes prêts, accord TMDb pour la bibliothèque, listes du moment lues, effet des recommandations (commencés sous 7 jours, finis sous 30, par rangée et par place) |
| Général | ce qui est remplacé dans Jellyfin : pour les suggestions (bandeaux comme Media Bar Enhanced) et l'onglet Suggestions des films, la section de l'accueil qui les remplit (titres de la bibliothèque seulement, calculée pour cet usage seul) ou Jellyfin ; « Plus comme ceci » ; pour chacun, où il se voit et qui le lit, ce qui est lu en plus de l'historique (dont les titres montrés sans être ouverts et les recommandations TMDb pour la bibliothèque), comptes ignorés, langue de l'interface |
| Accueil | sections personnalisées (« Ajouter une section » : source, sortes, contenu, filtres, ordre, taille) et ordre de priorité ; une ligne par rangée Home Screen Sections, dans l'ordre de la répartition : active ou non, titre, films et/ou séries (ou deux rangées séparées), contenu (bibliothèque seule, hors bibliothèque seuls ou mélange) ; listes du moment (période des tendances, titres lus, part des goûts dans l'ordre) ; façon de mélanger (un toutes les N cartes, ou libre selon le classement commun du moteur, sur ce que les deux ont : goût, note, sortie récente ; en option un minimum de titres hors bibliothèque montrés et des places « découverte » pour les mieux notés) ; taille des rangées. Ce qui dépend de Seerr ou du mode étendu est grisé avec la raison quand ils sont coupés |
| Listes | ce qui est montré, appliqué après le classement : part de hasard du jour, minimums de films et de séries, genres exclus, note et année minimales, titres déjà marqués (notés, en favori, demandés) proposés ou non, diversité (personnalisée, calibrée ou fixe), sagas, nouveautés de ce que le compte suit |
| Moteur *(avancé)* | chaque facteur de classement (favoris, demandes, abandons, ressemblances, vus ensemble, origine du titre, nouveauté, popularité, note, accord TMDb, caractéristiques de contenu) se coupe ou se règle en force (×0,25 à ×3) ; durées ; valeurs par défaut évaluées |
| Seerr | URL et clé, avec un bouton **Tester** qui utilise les valeurs saisies sans les enregistrer |
| Mode étendu | titres hors bibliothèque : activation, nombre et **audace des découvertes** (un curseur de prudente à aventureuse, qui règle d'un geste les votes et la note TMDb minimum de l'exploration, les genres explorés pour les pépites et le hasard du jour ; mesuré avec un vrai Seerr : votes médians des titres proposés divisés par 2 à 7 en aventureuse, note moyenne inchangée) ; (leur place sur l'accueil se règle dans l'onglet Accueil ; un titre hors bibliothèque ne va que dans une rangée, les titres de la bibliothèque qu'il remplace passent aux rangées suivantes, chaque rangée garde sa taille) ; sources (chacune se coupe) : recommandations et titres similaires des titres aimés, volets manquants des sagas, filmographies des réalisateurs, créateurs et scénaristes récurrents (dans au moins deux œuvres aimées, une saga comptant pour une seule ; seulement ce qui partage deux genres avec ces œuvres), les mieux notés de TMDb tous genres, des genres, thèmes (mots-clés qui décrivent le contenu, pas la fabrication : « adapté d'un livre » ou « scène après le générique » ne sont pas des thèmes), studios et chaînes, langues d'origine préférés et de leurs croisements (genre × thème, genre × langue), et des pépites peu connues (très bien notées, peu de votes), lus à des pages tirées au hasard chaque jour ; hasard du jour réglable ; l'aperçu montre l'apport de chaque source ; note, nombre de votes et durée d'un film minimaux (courts métrages écartés), jamais un remontage de films existants ; au recalcul complet, l'exploration Seerr n'est refaite que pour les comptes actifs récemment (lecture ou simple connexion), et au moins une fois par semaine pour les autres |
| Notifications | webhook, avec envoi de test |
| Calibrage *(avancé)* | méthode (automatique, modèle de choix appris, recherche par curseurs, réseau de neurones) avec un avertissement si l'historique ne suffit pas, résultat, application et retour en arrière ; voir ci-dessous |
| Aperçu | ce que voit actuellement un compte : ses rangées d'accueil dans l'ordre, en affiches, les titres hors bibliothèque à leur place et la raison de chaque proposition sous son titre (et, en mode développeur, l'apport de chaque source du mode étendu) |
| Journal | mode développeur : le journal de Reco+ en temps réel (ou de tout Jellyfin), filtrable, secrets masqués |

Niveau des réglages (sélecteur à droite des onglets, retenu par navigateur) ; un réglage caché garde sa valeur et reste enregistré :

- **Essentiels** (par défaut) : ce qu'il faut pour que tout marche — ce que Reco+ remplace, les rangées d'accueil (active ou non, titre, films/séries, contenu), Seerr, le mode étendu, les filtres et genres exclus, les comptes ignorés, la langue.
- **Avancés** : pour ajuster — les onglets Moteur (facteurs de classement, durées) et Calibrage, les listes du moment, le mélange, la tête de liste, les sagas, les sources de découverte.
- **Experts** : tous les réglages fins du moteur, de l'exploration et des statistiques du calibrage.
- **Mode développeur** (case à part : des outils, pas des réglages) : l'onglet Journal, l'export du jeu de calibrage, le chemin étape par étape de chaque méthode de calibrage, et l'apport de chaque source du mode étendu dans l'Aperçu.

L'onglet État s'ouvre sur un résumé (« Tout fonctionne » ou ce qu'il faut regarder) et une liste de mise en route avec des actions en un clic : lancer le premier calcul, **ajouter les rangées Reco+ à Home Screen Sections** (l'active et ajoute les rangées manquantes, comme le ferait l'administrateur dans ses réglages), relier Seerr. Après **Enregistrer**, un bandeau propose de recalculer et affiche l'Aperçu dès que le calcul est terminé.

**Page de chaque utilisateur.** Avec le plugin Plugin Pages, chaque compte a une page « Reco+ » dans son menu : son pays (automatique avec la raison, international, un ou plusieurs pays) et s'il voit les titres hors bibliothèque. Je décide dans l'onglet Général lesquels de ces réglages les utilisateurs peuvent changer ; fermés, c'est le serveur qui décide.

**Langue.** Le plugin est en français, anglais, allemand et espagnol : page, rangées et cartes de l'accueil, notifications. *Celle de Jellyfin* (par défaut) suit la langue de l'interface Jellyfin de chacun (sinon celle du serveur) ; choisir une langue l'impose à tous. Un titre de rangée laissé vide prend le titre par défaut dans la langue de celui qui le lit.

Chaque boîte est à côté de ce qu'elle règle, et les réglages fins d'une boîte n'apparaissent qu'au niveau Avancés ou Experts. Survolez (ou touchez) le **?** à côté d'un réglage pour son aide et sa valeur par défaut. Un seul bouton **Enregistrer** sauvegarde à la fois les réglages et les secrets saisis.

Le calibrage est expliqué dans [Calibrage et mesures](Calibrage-et-mesures-fr).

← Retour : [Accueil](Accueil-fr)
