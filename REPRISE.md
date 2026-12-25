# Reprise du projet Échecs

Document destiné à reprendre le développement dans une nouvelle conversation. Il résume le contexte, l'état du projet et les décisions prises.

## 1. Le projet

- **Nature** : jeu d'échecs en une seule page web (HTML, CSS et JavaScript, sans framework ni build).
- **Public** : la famille et les amis du propriétaire. Usage sur téléphone et ordinateur.
- **Langue de l'interface** : français.
- **Dossier local** : `C:\VS Code Workspace\Echecs`
- **Dépôt GitHub** : https://github.com/bugl1976/Echecs
- **Site publié (GitHub Pages)** : https://bugl1976.github.io/Echecs/
- **Aperçu de développement** : Live Server dans VS Code, à l'adresse `http://127.0.0.1:5501/index.html`.
- **Artifact claude.ai** (ancienne version, sans Firebase) : https://claude.ai/artifact/SwikAWnveAKvqZ4jmjeKHL

## 2. Fichiers du projet

| Fichier | Rôle |
|---|---|
| `index.html` | Le jeu complet : moteur d'échecs, IA, interface, tutoriel, mode en ligne. |
| `firebase-config.js` | Configuration du projet Firebase (identifiants publics du projet). |
| `firestore.rules` | Règles de sécurité Firestore, à publier dans la console Firebase. |
| `manifest.json` | Permet d'installer le jeu comme application sur téléphone. |
| `icon.svg` | Icône de l'application. |
| `README.md` | Guide pour les utilisateurs. |
| `REPRISE.md` | Ce document. |

Le jeu est entièrement dans `index.html`. Il n'y a ni build, ni dépendance à installer.

## 3. Fonctionnalités en place

**Contre l'ordinateur**
- Choix de la couleur, niveau de difficulté de 1 à 5 (Débutant, Facile, Intermédiaire, Avancé, Expert).
- Aide : met en évidence les pièces jouables.
- Boutons « Nouvelle partie », « Annuler » (retire le dernier coup de l'utilisateur et la réponse de l'IA), « Retourner » le plateau.
- Historique des coups replié par défaut.

**En ligne (Firestore)**
- « Créer une partie » génère un identifiant à 6 caractères et un lien `…#p-IDENTIFIANT`.
- Ouvrir le lien rejoint la partie automatiquement en tant que Noirs (si la place est libre).
- Chaque joueur a une identité locale (jeton stocké dans le navigateur, clé `echecs-IDENTIFIANT`).
- Les coups sont stockés dans le document `games/IDENTIFIANT` sous forme de liste `hist` (`from`, `to`, `promo`).
- Demande d'annulation du dernier coup : champ `undo`. L'adversaire accepte ou refuse.
- Proposition de recommencer : champ `restart`. Accepter vide l'historique.
- Une demande n'est valable que si aucun coup n'a été joué depuis (`n` égal à la longueur de `hist`).
- Le nom d'un joueur est stocké dans `seats`. Il est mis à jour si le joueur le modifie.

**Apprendre**
- 5 leçons : plateau, but du jeu, les pièces (démonstration interactive), règles spéciales, conseils.
- Bouton d'entraînement contre l'ordinateur, niveau 1, avec aide.

**Affichage**
- Plateau carré à cases de taille égale (lignes et colonnes en `minmax(0,1fr)`).
- Cases d'arrivée possibles coloriées en vert translucide ; captures entourées d'un anneau.
- Pièces blanches et noires en forme pleine, couleur donnée par le CSS.

## 4. Choix techniques

- **Moteur** : écrit à la main. Génération des coups légaux, roque, prise en passant, promotion, échec et mat, pat, règle des 50 coups.
- **IA** : minimax avec élagage alpha-bêta et recherche de captures (quiescence). Profondeur de 1 à 4 selon le niveau. Le niveau 1 joue aléatoirement une fois sur deux.
- **Firebase** : SDK 10.12.2 en mode « compat », chargé depuis `gstatic.com`. Le code utilise `firebase.firestore()`, `db.collection('games').doc(id)`, `onSnapshot`, `set`.
- **Repli** : si Firebase n'est pas chargé (par exemple dans l'aperçu claude.ai), le mode en ligne affiche un message et ne plante pas.
- **Rafraîchissement dans claude.ai** : la partie contre l'ordinateur est sauvegardée via `window.claude.hot` si disponible.

## 5. Firebase

- Projet : `echecs-27993` (console Firebase).
- Base : Cloud Firestore, mode production, région europe-west.
- Règles publiées : lecture libre ; création d'un document `games` avec `hist` vide et `seats` ; mise à jour si `hist` est une liste de 400 coups au plus et `seats` une map ; suppression interdite.
- Pas de Firebase Authentication pour l'instant.
- Les règles ne vérifient pas la légalité des coups : c'est le navigateur qui le fait. Un joueur déterminé peut donc tricher.

## 6. Publication

1. Modifier les fichiers dans `C:\VS Code Workspace\Echecs`.
2. Dans le terminal VS Code, depuis ce dossier :
   ```
   git add .
   git commit -m "Description du changement"
   git push
   ```
3. Attendre une à deux minutes, puis recharger https://bugl1976.github.io/Echecs/.

Le dépôt a été créé dans le compte GitHub `bugl1976`. Les réglages Pages sont sur la branche `main`, dossier `/ (root)`.

## 7. Décisions prises

- Pas de classement ni de comptes utilisateurs pour l'instant. La piste envisagée : connexion Google via Firebase Authentication, puis profils et Elo. Un classement fiable demande des Cloud Functions (plan Blaze).
- Les parties contre l'ordinateur ne comptent pas dans un classement.
- Le mode en ligne fonctionne sans serveur à gérer, grâce à Firestore.
- Le jeu n'utilise pas de framework, pour rester lisible et facile à modifier.

## 8. Limites connues

- Quiconque connaît le lien d'une partie peut la consulter et y jouer.
- Pas de vérification côté serveur des coups ni des résultats.
- Les deux joueurs doivent utiliser des navigateurs différents, ou une fenêtre privée, pour être deux identités distinctes.
- L'icône est au format SVG. Certains iPhone préfèrent un PNG de 180 × 180 pixels.
- La version sur claude.ai n'a pas accès à Firebase : le mode en ligne n'y fonctionne pas.
- Le mode « En ligne » n'a pas été testé sur téléphone au moment de la rédaction.

## 9. Pour reprendre dans une nouvelle conversation

Donnez à Claude :
- ce document (`REPRISE.md`) ;
- le fichier `index.html` si les modifications portent dessus ;
- votre demande précise, par exemple « ajouter X » ou « corriger Y ».

Points d'attention pour les modifications :
- Toute modification de `index.html` doit être poussée sur GitHub pour être visible sur téléphone.
- Ne pas stocker de secrets dans le projet : seule la configuration publique Firebase est dans `firebase-config.js`.
- Les règles Firestore se modifient dans la console Firebase, pas dans le dépôt, même si une copie se trouve dans `firestore.rules`.
