*[English](Extended-mode) · Français · [Accueil](Accueil-fr)*

# Mode étendu : titres hors bibliothèque

Facultatif, avec Seerr. Reco+ propose aussi des titres **absents de la bibliothèque**, trouvés dans le catalogue TMDb à partir de ce que chaque compte aime, puis classés par **le même moteur et le même garde-fou** que la bibliothèque. Rien n'est jamais demandé automatiquement.

## 1. D'où viennent les candidats

Chaque source se coupe (onglet Mode étendu). Les « titres aimés » sont les **30** plus aimés du compte.

| Source | Ce qu'elle lit |
|---|---|
| **Proches des titres aimés** | recommandations et titres similaires TMDb de chaque titre aimé (2 pages chacun) |
| **Volets manquants des sagas** | les autres films des sagas dont un titre est aimé, dans l'ordre de sortie |
| **Ses auteurs** | la filmographie des réalisateurs, créateurs et scénaristes présents dans au moins **2 œuvres** aimées (une saga compte pour une seule) ; seulement ce qui partage **deux genres** avec ces œuvres |
| **Les mieux notés** | tous genres confondus (au moins 1 000 votes) |
| **Ses genres préférés** | les mieux notés des 5 genres qui pèsent le plus |
| **Ses thèmes** | les 10 mots-clés TMDb présents dans au moins 2 œuvres aimées ; jamais un mot-clé de fabrication (« adapté d'un livre », « scène après le générique », « suite », « remake »…) |
| **Ses studios et chaînes** | présents dans au moins 3 œuvres aimées |
| **Ses langues d'origine** | qui pèsent au moins 15 % des titres aimés |
| **Croisements de ses goûts** | genre × thème, genre × langue d'origine : plus précis qu'une piste seule |
| **Pépites peu connues** | très bien notées (≥ 7,8) mais peu votées (50 à 500 votes), tous genres et genres préférés |

Les listes de découverte sont lues à la page 1, puis à des **pages tirées au hasard chaque jour** (propres au compte) : chaque jour, d'autres titres.

## 2. Fusion et filtres

- **Fusion équilibrée** : à chaque tour, chaque source donne autant de titres que son poids, sans doublon, jusqu'au budget de **200** fiches détaillées par compte. Aucune source ne peut prendre toutes les places.
- **Écartés** : déjà dans la bibliothèque, déjà demandé ou en liste de suivi, vu, masqué, pas encore sorti, interdit par le contrôle parental (classification connue et pas au-dessus de la limite du compte : plus strict que Jellyfin), moins de **50 votes** TMDb (toutes sources), film de moins de **40 minutes**, **remontage** de films existants.
- Exploration (genres, thèmes, studios, langues, mieux notés) : note TMDb d'au moins **7,5** et au moins **500 votes**.

## 3. Classement

Les candidats retenus reçoivent des vecteurs de contenu comme ceux de la bibliothèque, puis sont notés par le **même score** (goût, garde-fou, bonus — l'accord TMDb y compte aussi) et classés avec les mêmes règles (diversité, sagas : un volet seulement si les précédents sont vus). Un **hasard du jour** réglable (0,3) fait changer de place les titres de valeur proche ; un titre nettement moins bon ne passe jamais devant un très bon. **40 titres** sont gardés par compte.

## 4. Audace des découvertes

Un curseur, de prudente à aventureuse, règle d'un geste les votes et la note minimum de l'exploration, les genres explorés pour les pépites et le hasard du jour. Le milieu (équilibrée) correspond aux valeurs par défaut. Mesuré avec un vrai Seerr : en aventureuse, les votes médians des titres proposés sont divisés par 2 à 7, note moyenne et goût inchangés.

## 5. Placement dans les rangées

Un titre hors bibliothèque ne va que dans **une** rangée, celle du haut d'abord, selon ce que chaque rangée cherche ; les titres de la bibliothèque qu'il remplace passent aux rangées suivantes, et chaque rangée garde sa taille.

Dans une rangée « mélange » :

- **À intervalle fixe** (par défaut) : un titre hors bibliothèque toutes les **3 cartes** ;
- **Libre** : bibliothèque et hors bibliothèque notés ensemble sur ce qu'ils ont en commun (goût, note, sortie récente — pas « vus ensemble » ni la popularité dans le foyer, que seuls les titres de la bibliothèque peuvent avoir), avec en option un minimum par rangée et des **places découverte** pour les mieux notés.

## 6. Affichage

Avec Jellyfin Enhanced relié à Seerr : ses cartes, sa fiche et son bouton **Demander**, avec l'état Seerr du moment (Reco+ demande à Jellyfin Enhanced de charger son module Seerr sur l'accueil). Sinon : les cartes de Reco+, qui ouvrent la page Seerr, et son propre bouton Demander. La demande est toujours faite **au nom du compte**, avec ses droits et quotas Seerr.

## 7. Coût

L'exploration est la partie longue d'un calcul (appels Seerr limités en rythme pour ne pas le surcharger ; listes et fiches en cache). Elle n'est refaite au calcul complet que pour les comptes actifs ces 30 derniers jours (une lecture ou une simple connexion), et au moins une fois par semaine pour les autres. Ordre de grandeur mesuré : 30 comptes en ~8 s avec un cache chaud ; le premier calcul, cache froid, dépend du réseau (2 à 3 minutes).

→ Suite : [Calibrage et mesures](Calibrage-et-mesures-fr)
