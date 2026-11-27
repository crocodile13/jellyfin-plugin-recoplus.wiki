*[English](The-score) · Français · [Accueil](Accueil-fr)*

# Le score

Chaque titre que le compte n'a pas vu (le **candidat**) reçoit un score. Il se fait en deux temps : le **goût** décide seul de l'ordre, puis des **bonus** départagent, mais seulement parmi les titres déjà dans les goûts.

## 1. Le goût

```
goût = 1,0 × goûts d'ensemble
     + 2,0 × titre aimé le plus proche
     + 0,3 × vus ensemble
     − 0,6 × ressemblance aux abandons
     + 0,1 × origine du titre
     (+ goût du moment, + heure de la journée : coupés par défaut)
```

**Origine du titre** (langue et pays de production) : la familiarité du compte avec elle — la part de ses titres aimés de cette origine, plus au départ 2 titres fictifs dans la langue et du pays du compte (voir le pays dans [Rangées d'accueil](Rangees-d-accueil-fr)). Chaque titre prend son origine la plus familière, comparée à la moyenne des candidats : une comédie française remonte un peu pour un compte français, un drame d'un pays dont il ne regarde rien descend un peu, et un compte qui aime les séries coréennes les garde devant. Mode international : aucun pays favorisé, seulement ce que le compte regarde. J'ai choisi de l'activer avec un poids prudent : sur le banc de test (comptes simulés, tous français), 0,3 faisait baisser la part des goûts dans le top 10, 0,1 la garde et sert bien mieux le compte francophile. Pas encore mesuré sur de vrais historiques.

Les ingrédients sont décrits dans [Ressemblance entre titres](Ressemblance-entre-titres-fr). Le poids du titre le plus proche (2,0) est le plus fort : prolonger un goût précis rend mieux que coller à une moyenne.

## 2. Le garde-fou

Les candidats sont rangés par goût. Seuls les **60 premiers** peuvent recevoir des bonus, avec une part qui décroît avec le rang :

`part du bonus = max(0, 1 − rang / 60)` — 1 pour le premier, ½ pour le 30ᵉ, 0 à partir du 60ᵉ.

Sans cette règle, les nouveautés étaient poussées à tout le monde (par exemple des animés à fan service à un compte qui ne regarde que du Ghibli). Le garde-fou ne se coupe pas.

## 3. Les bonus réservés

Pour un candidat de goût `g > 0` et de part de bonus `p` :

```
score = goût + g × p × (bonus)
bonus = 2,0 × nouveauté + 0,5 × popularité + 0,1 × note
      + 0,5 × accord TMDb + 0,3 × avis du foyer (+ sortie récente : coupée)
```

Les bonus sont **multiplicatifs** : ils agrandissent un goût existant, ils n'en créent pas.

| Ingrédient | Calcul |
|---|---|
| **Nouveauté** | `e^(−jours depuis l'ajout / 45)` ; poids plafonné à 4 |
| **Popularité** | dans le foyer : `ln(1 + comptes qui l'ont vu) / ln(1 + max)` ; avec la tendance TMDb du moment : `1 − (1 − foyer) × (1 − 0,5 × intensité)`, intensité `1/√(1 + place dans la liste)` |
| **Note** | note de la communauté ramenée vers 6,5 quand elle repose sur peu de votes (moyenne bayésienne, 150 votes fictifs : 9/10 sur 12 votes ≈ 6,7, sur 20 000 = 9), puis `(note − 6,5) / 2` borné entre −1 et 1 ; source réglable (communauté, critiques, la meilleure, la moyenne) |
| **Accord TMDb** (avec Seerr) | TMDb recommande-t-il ce titre à partir de plusieurs titres aimés du compte ? Chaque mention pèse l'amour du titre source et s'atténue avec sa place (`1/√(1 + place)`) ; un titre recommandé partout est atténué comme un mot trop fréquent |
| **Avis du foyer** | avis Jellyfin Enhanced des **autres** comptes, mêlés à 2 avis neutres fictifs : un seul 5 étoiles pèse peu, cinq concordants beaucoup |
| **Sortie récente** | `e^(−jours depuis la sortie / 365)` ; coupé par défaut (non évalué) |

## 4. Montré sans être ouvert

Un titre resté plusieurs jours à l'écran du compte sans être ouvert est un « non » discret :

`perte = 0,4 × (1 − e^(−jours affichés / 7)) × ½^(jours depuis le dernier affichage / 30)`

Il perd au plus 40 % de son score, progressivement, puis le récupère avec le temps. L'ouvrir remet le compteur à zéro.

## 5. Titres demandés

Un titre demandé dans Seerr (ou mis en liste de suivi) et jamais regardé :

- est noté **sans sa propre demande** (sinon il se ressemblerait parfaitement à lui-même) ;
- n'est montré dans **aucune rangée** pendant une demi-vie (21 jours) après la demande : le compte sait déjà qu'il le veut. Une fois **arrivé dans la bibliothèque**, il passe quelques jours en tête (voir [Du score à la liste](Du-score-a-la-liste-fr)), puis il est classé comme n'importe quel titre ;
- revient ensuite progressivement : son score est multiplié par `1 − ½^(âge / 21 jours)`. Une vieille demande oubliée qui colle aux goûts peut refaire surface.

## 6. Nouveau compte

Sans goût connu, tous les titres auraient le même score. Un **a priori** est ajouté : ce que regarde le foyer, puis la note de la communauté. Son poids s'efface continûment avec le goût du compte (moitié vers deux titres aimés, négligeable ensuite).

## 7. Correction apprise (facultatif)

Si un calibrage « réseau de neurones » a été appliqué, une petite correction non linéaire (96 paramètres) apprise sur ces mêmes ingrédients s'ajoute au score. Rien par défaut. Voir [Calibrage et mesures](Calibrage-et-mesures-fr).

→ Suite : [Du score à la liste](Du-score-a-la-liste-fr)
