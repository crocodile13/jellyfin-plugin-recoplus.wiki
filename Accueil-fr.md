*[English](Home) · Français*

# Reco+ : comment fonctionnent les recommandations

Ce wiki explique **exactement** comment Reco+ choisit ce qu'il propose à chaque compte, de la lecture de l'historique jusqu'aux cartes de l'accueil. Il décrit la version 1.1.1 ; les valeurs citées sont les valeurs par défaut (presque toutes réglables, onglet Moteur ou Mode étendu).

Pour installer et configurer le plugin, voir le [README](https://github.com/crocodile13/jellyfin-plugin-recoplus/blob/main/README.fr.md).

## En une phrase

Pour chaque compte, Reco+ transforme tout ce que le compte a fait (vu, abandonné, aimé, noté, demandé, masqué) en un **goût** pondéré dans le temps, note chaque titre qu'il n'a pas vu selon sa **ressemblance** à ce goût, n'accorde les **bonus** (nouveauté, popularité, note…) qu'aux titres déjà dans ses goûts, puis compose ses **rangées d'accueil** sans doublon, avec en option des titres absents de la bibliothèque trouvés via Seerr.

## Le chemin complet

```mermaid
flowchart TD
    A["Historique Jellyfin<br/>favoris, notes"] --> S["Signal de chaque titre<br/>aimé / neutre / abandonné"]
    B["Jellyfin Enhanced<br/>avis, titres masqués"] --> S
    C["Seerr<br/>demandes, listes de suivi"] --> S
    S --> G["Goût du compte<br/>profil + titres aimés"]
    M["Métadonnées<br/>genres, mots-clés, personnes…"] --> V["Vecteurs de contenu"]
    V --> SC
    G --> SC["Score de chaque candidat<br/>goût, puis bonus réservés"]
    H["Ce que regarde le foyer"] --> SC
    T["TMDb via Seerr<br/>accord, tendances, votes"] --> SC
    SC --> R["Classement<br/>diversité, sagas, titres en tête"]
    R --> RW["Rangées d'accueil<br/>sans doublon"]
    X["Mode étendu : exploration Seerr"] --> RW
    RW --> UI["Accueil, Suggestions,<br/>Plus comme ceci"]
```

## Les pages

1. [Ce que Reco+ lit](Ce-que-Reco-lit-fr) — les sources : historique, favoris, notes, avis, masquages, demandes, TMDb, affichages.
2. [Du visionnage au goût](Du-visionnage-au-gout-fr) — comment chaque titre devient un signal positif ou négatif, et comment il vieillit.
3. [Ressemblance entre titres](Ressemblance-entre-titres-fr) — vecteurs de contenu et « vus ensemble ».
4. [Le score](Le-score-fr) — les ingrédients, la formule, le garde-fou.
5. [Du score à la liste](Du-score-a-la-liste-fr) — diversité, sagas, titres en tête, filtres, hasard du jour.
6. [Rangées d'accueil](Rangees-d-accueil-fr) — « Pour toi », listes du moment, « Parce que … », nouveautés, suite ; raisons affichées.
7. [Mode étendu](Mode-etendu-fr) — titres hors bibliothèque : exploration, filtres, classement, placement.
8. [Calibrage et mesures](Calibrage-et-mesures-fr) — réglage automatique sur l'historique, et ce qui a été mesuré.
9. [Calcul et robustesse](Calcul-et-robustesse-fr) — quand et comment tout est calculé, garde-fous de compatibilité, sécurité.
10. [Réglages](Reglages-fr) — chaque onglet de la page de configuration et les niveaux de réglages.

## Principes de conception

- **Le goût décide, les bonus départagent.** Un titre sans lien avec le compte n'est jamais poussé, même neuf et populaire ([Le score](Le-score-fr)).
- **Rien n'est ajouté sans mesure.** Chaque idée est évaluée par rejeu de l'historique et validation croisée par comptes ; sans gain prouvé, elle reste coupée ([Calibrage et mesures](Calibrage-et-mesures-fr)).
- **Déterministe.** Mêmes données, mêmes listes ; seul le « hasard du jour », réglable, change d'un jour à l'autre.
- **Précalculé.** Les listes sont calculées en arrière-plan : aucune page de Jellyfin n'attend Reco+.
- **Prudent avec l'extérieur.** Seerr, TMDb et les autres plugins sont facultatifs ; une partie qui ne colle plus à Jellyfin se coupe d'elle-même.
