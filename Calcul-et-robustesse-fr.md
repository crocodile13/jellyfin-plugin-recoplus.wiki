*[English](Computation-and-robustness) · Français · [Accueil](Accueil-fr)*

# Calcul et robustesse

## 1. Quand les listes sont calculées

Les listes sont **précalculées** et servies depuis la mémoire : aucune page de Jellyfin n'attend Reco+.

- **Un compte** est recalculé quand son activité se calme : 2 minutes sans nouvelle fin de lecture, marquage, favori ou note (chaque action repousse le recalcul, pour regrouper un marathon), et au plus une fois toutes les 15 minutes.
- **Tous les comptes** (calcul complet, tâche planifiée avec avancement visible) : après des ajouts à la bibliothèque, nouveaux épisodes compris (au plus une fois par heure), au démarrage si aucun compte n'a encore de liste, ou à la main (« Recalculer maintenant »). Pas de calcul nocturne par défaut. Une demande faite pendant un calcul complet attend sa fin et part juste après : des réglages récents ne sont jamais perdus.
- Enregistrer des réglages ou appliquer un calibrage ne recalcule pas tout seul : « Recalculer maintenant », sinon chaque compte prend les nouveaux réglages à sa prochaine activité.

## 2. Comment se déroule un calcul complet

1. Bibliothèque et historiques (une requête en lecture seule), relevé Seerr (demandes, listes de suivi), avis et masquages de Jellyfin Enhanced.
2. Listes TMDb du moment et accord TMDb (avec Seerr, en cache).
3. Exploration du mode étendu pour les comptes actifs.
4. Vecteurs de contenu et « vus ensemble ».
5. Chaque compte **en parallèle** (la moitié des cœurs par défaut) : candidats, score, classement, rangées, titres hors bibliothèque et composition des rangées.
6. Écriture des listes (fichier temporaire puis renommage : jamais de fichier à moitié écrit).

Mémoire bornée partout (index, caches) : un serveur modeste ne tombe pas à cause d'un calcul. Un calcul qui échoue laisse les listes précédentes en service. L'exploration Seerr d'un calcul complet dure au plus 8 minutes (réglages d'exploration poussés à leurs maximums) : les comptes restants gardent leurs titres hors bibliothèque et sont explorés au calcul suivant. Une écriture impossible dans le dossier de données du plugin (disque plein, droits), quel que soit le fichier (listes, préférences, historique, caches Seerr, secrets), lève une alerte qui nomme les fichiers concernés ; ce que Reco+ conserve reste en mémoire tant que Jellyfin tourne, et l'alerte tombe une fois chaque fichier réécrit. Chaque fichier n'est écrit que par une écriture à la fois.

## 3. Garde de compatibilité

Au démarrage, Reco+ vérifie la version de Jellyfin et chaque point d'accroche qu'il utilise (services, contrôleurs et leurs paramètres, lecture de l'historique, plugins facultatifs).

- Une partie qui ne colle plus se **coupe d'elle-même**, et Jellyfin reprend son comportement normal pour elle. De même pour une partie qui lève 5 erreurs en 10 minutes.
- Vous êtes prévenu par le journal d'activité de Jellyfin, un bandeau rouge sur la page du plugin, et en option un webhook (ntfy, Gotify, Discord, JSON).
- Versions testées : les 3 dernières versions mineures de Jellyfin (12.2 à 12.4 aujourd'hui) ; la CI compile aussi contre les derniers paquets 12.x et vérifie chaque semaine si une nouvelle version est sortie.

## 4. Cohabitation avec les autres plugins

- **Home Screen Sections** : rangées déclarées à HSS ; Reco+ ne remplit que les rangées que HSS montre à chaque compte.
- **Jellyfin Enhanced** : lu sans rien modifier ; son filtre de titres masqués s'applique encore aux suggestions de Reco+.
- **Media Bar Enhanced** : avec son option « Personalized Recommendations », elle affiche les recommandations de Reco+.
- Le script de l'accueil est ajouté à la volée à la page web (comme le fait Jellyfin Enhanced), sans écrire dans le dossier web ; la page réécrite est revérifiée à chaque chargement.

## 5. Sécurité et vie privée

- **Droits** : chaque liste passe par les règles d'accès de Jellyfin pour le compte (bibliothèques, contrôle parental).
- **Secrets** (clé Seerr, URL et jeton du webhook) : fichier séparé (droits 600), jamais renvoyés par l'API ; la page n'en montre que les 4 derniers caractères ; la clé de Seerr et le jeton du webhook sont liés à l'adresse pour laquelle ils ont été saisis : une adresse changée ensuite ne les reçoit jamais, la page demande de les saisir à nouveau ; aucune redirection n'est suivie ; le journal masque ce qui y ressemble.
- **Données externes validées** : identifiants TMDb, chemins d'images ; aucun HTML venu de l'extérieur n'est inséré dans la page. Toute entrée est tenue pour hostile (requête d'un compte, réponse de Seerr, métadonnées, fichiers des autres plugins) : taille bornée avant lecture (une requête trop grosse est refusée), délais, types vérifiés ; le test d'intégration le vérifie avec un faux Seerr malveillant, une bibliothèque piégée et des requêtes absurdes.
- **Compte supprimé** : au calcul complet suivant, tout ce que Reco+ gardait sur lui (listes, titres montrés, propositions, préférences) est oublié, et les fichiers sont réécrits aussitôt, sans attendre leur écriture habituelle.
- L'**export du jeu de calibrage** est pseudonymisé (comptes renommés u01, u02…, ni nom ni identifiant).

← Retour : [Accueil](Accueil-fr)
