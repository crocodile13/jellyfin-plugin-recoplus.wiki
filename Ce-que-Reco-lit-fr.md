*[English](What-Reco-reads) · Français · [Accueil](Accueil-fr)*

# Ce que Reco+ lit

Reco+ ne demande rien aux comptes : il lit ce qui existe déjà. Chaque source facultative peut être coupée (onglet Général) ; sans elle, le reste fonctionne.

## Toujours

| Source | Ce qui en est tiré |
|---|---|
| **Historique de lecture de Jellyfin** (base `UserData`, une seule requête en lecture seule) | pour chaque compte et chaque titre : vu ou non, position de lecture (part regardée), nombre de lectures, dernière date, épisodes vus d'une série |
| **Favoris** | film, série, saison ou épisode en favori, chacun à son niveau |
| **Note de Jellyfin** (« j'aime », pouce) | un avis explicite, positif ou négatif |
| **Métadonnées de la bibliothèque** | genres, mots-clés (TMDb), studios, acteurs principaux, réalisateurs, scénaristes, créateurs, année, sorte (film/série), date d'ajout, note de la communauté et des critiques, collections, durée des épisodes, langue et pays d'origine |
| **Droits du compte** | bibliothèques autorisées, contrôle parental, étiquettes bloquées : toute liste passe par les règles de Jellyfin |

Les **comptes ignorés** (invité, test, enfant…) n'ont pas de recommandations Reco+ et leur historique ne compte pas pour le foyer.

## Facultatif

| Source | Ce qui en est tiré | Sans elle |
|---|---|---|
| **Jellyfin Enhanced** (lu sans rien modifier) | avis 1 à 5 étoiles de chaque compte ; titres masqués partout (« pas intéressé ») | ni avis du foyer, ni masquages |
| **Playback Reporting** | date du **premier** vrai lancement de chaque titre (Jellyfin ne garde que la dernière) ; lectures des anciens fichiers remplacés par Radarr/Sonarr rattachées au titre actuel | dates moins précises (utile surtout au calibrage) |
| **Seerr** | demandes et listes de suivi de chaque compte lié ; nombre de votes TMDb derrière chaque note ; recommandations TMDb des titres aimés ; listes du moment (tendances, les plus populaires de tous les temps, nouvelles sorties, à venir) ; tout le mode étendu | pas de mode étendu, pas de listes du moment, pas d'accord TMDb |
| **Navigateur** (script de l'accueil) | le fuseau horaire et les langues du navigateur du compte connecté, pour deviner son pays (dates des nouvelles sorties, origine des titres) ; rien d'autre | pays tiré des langues de Jellyfin, sinon du serveur |
| **Page Reco+ de chaque utilisateur** (Plugin Pages) | ce que le compte y a choisi, si je le lui ouvre : son pays, couper les titres hors bibliothèque | réglages du serveur |
| **Titres montrés sans être ouverts** | le script de l'accueil note, une fois par jour, chaque carte d'une rangée Reco+ restée au moins une seconde à l'écran du compte connecté (onglet au premier plan), et les titres qu'il ouvre | pas d'effet « montré sans être ouvert » |
| **Activité de l'accueil** (à partir de 1.7.0 ; coupée par défaut, déconseillée sur un petit foyer) | si je l'active (onglet Général, « Mesure de l'activité de l'accueil »), le script de l'accueil note les cartes vues, ouvertes et demandées dans les sections Reco+, avec la section, la place et les réglages de la section à ce moment ; je choisis les sortes notées, le détail (par compte, ou des totaux seulement sans compte ni titre), la durée gardée (90 jours par défaut), les comptes et les sections suivis, et si chacun peut refuser dans sa page. Résumé dans l'onglet État, export pseudonymisé ; « Effacer des données » efface tout de suite, pour les comptes choisis ou pour tous, cette activité, les titres montrés et le registre des propositions (jamais l'historique de Jellyfin) | rien n'est noté |

## Dates inconnues et marquages en masse

- Un titre marqué « vu » sans date, ou marqué **en masse** (au moins 4 titres « commencés » — ou « finis » — à moins de 2 minutes d'écart), compte comme un **goût ancien** : ni ignoré, ni pris pour le coup de cœur d'hier.
- Un titre commencé bien avant puis marqué fini en masse garde sa vraie date de début.
- Avec Playback Reporting, la date d'un titre est sa dernière **vraie** lecture, que « marquer comme vu » ne réécrit pas.

## Doublons

Un titre présent deux fois (même identifiant TMDb, par exemple dans deux bibliothèques) n'est proposé qu'une fois, et pas du tout si l'une des copies a été vue.

## Ce que Reco+ n'envoie nulle part

Rien ne quitte le serveur, sauf les appels à **votre** Seerr (qui interroge TMDb) et, si vous en avez configuré un, le **webhook** de notification, qui ne reçoit que des alertes (une partie coupée, un calcul en échec), jamais de données de visionnage. Aucune demande n'est jamais faite automatiquement : un bouton « Demander » agit au nom du compte, avec ses droits et quotas Seerr.

→ Suite : [Du visionnage au goût](Du-visionnage-au-gout-fr)
