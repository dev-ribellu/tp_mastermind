# 🎯 Mastermind

Un jeu classique de déduction de code implémenté en HTML, CSS et JavaScript vanilla.

![Mastermind](https://img.shields.io/badge/Version-1.0-red?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Description

Ce projet est une version web interactive du célèbre jeu **Mastermind**. Le joueur doit deviner un code secret composé de 4 couleurs en utilisant les indices fournis après chaque tentative.

## 🎮 Règles du jeu

1. Un **code secret** de 4 couleurs est généré aléatoirement
2. Les couleurs disponibles sont : 🔴 **Rouge**, 🔵 **Bleu**, 🟢 **Vert**, 🟡 **Jaune**
3. Le joueur soumet une combinaison de 4 couleurs
4. Le jeu indique pour chaque tentative :
   - ✅ **Bien placés** : nombre de couleurs correctes à la bonne position
   - ⚠️ **Mal placés** : nombre de couleurs correctes mais à la mauvaise position
5. Le joueur **gagne** lorsqu'il trouve les 4 couleurs correctement placées

## 🚀 Fonctionnalités

- ✨ Interface moderne et élégante inspirée de la charte graphique Mastermind
- 🎨 Pions colorés avec effet glossy (style années 2000)
- 📊 Console en temps réel affichant toutes les tentatives
- 🔍 Bouton pour révéler le code secret (termine la partie)
- 🔄 Bouton pour démarrer une nouvelle partie à tout moment
- 📱 Design responsive (fonctionne sur mobile et desktop)
- 🎭 Éclairage dramatique et effets visuels
- 🏆 Animation de victoire

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|------------|-------------|
| **HTML5** | Structure de la page |
| **CSS3** | Styles avancés (gradients, animations, pseudo-éléments) |
| **JavaScript** | Logique du jeu et interactions |

## 📂 Structure du projet

```
master-mind/
│
├── index.html      # Page principale avec structure HTML et logique JavaScript
├── style.css       # Feuille de styles avec design Mastermind
├── readme.md       # Documentation du projet
└── text            # Fichier de référence/notes
```

## 🎯 Architecture du code

### Fichier `index.html`

**Variables principales :**
```javascript
taille = 4;                    // Taille du code secret
let secretCode = [];           // Code secret généré
const colors = [...];          // Couleurs disponibles
let traiteSecret = [];         // Suivi des positions traitées
let nbGoodPlace = 0;          // Compteur de bien placés
let nbBadPlace = 0;           // Compteur de mal placés
```

**Fonctions principales :**

| Fonction | Description |
|----------|-------------|
| `generateSecretCode()` | Génère un code secret aléatoire de 4 couleurs |
| `newTurn()` | Réinitialise le tableau de suivi pour une nouvelle tentative |
| `goodPlace(secret, essai)` | Vérifie les couleurs bien placées |
| `badPlace(secret, essai, traiteEssai)` | Vérifie les couleurs mal placées |
| `tryEssai(essai)` | Orchestre la validation d'une tentative |
| `testEssai()` | Gère l'envoi d'une tentative depuis l'interface |
| `newGame()` | Démarre une nouvelle partie |
| `revealSecret()` | Révèle le code secret |

### Fichier `style.css`

**Éléments clés du design :**

- **Fond anthracite/noir** (`#2a2a2a`) évoquant le plateau de jeu
- **Titre rouge vif** (`#ff0000`) avec lettrage en majuscules
- **Pions colorés** avec effet glossy via `radial-gradient` et pseudo-élément `::before`
- **Boutons** avec bordures rouges et effets de survol
- **Console** style terminal rétro avec texte vert sur fond noir
- **Animations** : `winPulse` pour la victoire

## 🎨 Charte graphique

Le design s'inspire de la charte graphique officielle du jeu Mastermind :

### Couleurs principales
- 🔴 **Rouge vif** (`#ff0000`) - Titre et boutons principaux
- ⚫ **Gris anthracite/Noir** (`#2a2a2a`, `#1a1a1a`) - Fond
- ⚪ **Blanc** (`#ffffff`) - Textes et contrastes
- 🟢 **Vert terminal** (`#00ff00`) - Console

### Couleurs des pions
- 🔴 **Rouge** : `radial-gradient(#ff4444, #cc0000)`
- 🔵 **Bleu** : `radial-gradient(#4488ff, #0055cc)`
- 🟢 **Vert** : `radial-gradient(#44ff44, #00cc00)`
- 🟡 **Jaune** : `radial-gradient(#ffff44, #cccc00)`

### Typographie
- Police : **Arial Black**, Helvetica Neue (Sans-Serif grasse)
- Style : **MAJUSCULES** partout
- Espacement : `letter-spacing` augmenté pour l'impact visuel

## 🖥️ Installation et utilisation

### Prérequis
Aucun ! Juste un navigateur web moderne.

### Lancement
1. Cloner ou télécharger le projet
2. Ouvrir le fichier `index.html` dans votre navigateur
3. Jouer ! 🎮

```bash
# Cloner le projet
git clone [url-du-repo]

# Ouvrir dans le navigateur
start index.html  # Windows
open index.html   # macOS
xdg-open index.html  # Linux
```

## 📖 Comment jouer

1. **Sélection des couleurs** : Utilisez les 4 menus déroulants pour choisir vos couleurs
2. **Validation** : Cliquez sur le bouton "TESTER" (rouge)
3. **Interprétation** :
   - Regardez le nombre de **bien placés** (vert) et **mal placés** (orange)
   - Consultez la **console** pour l'historique détaillé
4. **Itération** : Ajustez votre proposition en fonction des indices
5. **Victoire** : Trouvez les 4 couleurs correctement placées !

### Exemple de partie

```
Code secret : [🔵 blue, 🟡 yellow, 🟢 green, 🔴 red]

Essai 1 : [🔴 red, 🔵 blue, 🟡 yellow, 🟢 green]
→ Bien placés : 0
→ Mal placés : 4

Essai 2 : [🔵 blue, 🟢 green, 🔴 red, 🟡 yellow]
→ Bien placés : 1 (blue en position 0)
→ Mal placés : 3

Essai 3 : [🔵 blue, 🟡 yellow, 🟢 green, 🔴 red]
→ Bien placés : 4
→ 🎉 GAGNÉ !
```

## 🔧 Algorithme de vérification

### Étape 1 : Bien placés (`goodPlace`)
```javascript
Pour chaque position i de 0 à 3 :
  Si essai[i] == secret[i] :
    → Incrémenter nbGoodPlace
    → Marquer traiteSecret[i] et traiteEssai[i] comme true
```

### Étape 2 : Mal placés (`badPlace`)
```javascript
Pour chaque position i non traitée dans l'essai :
  Pour chaque position j dans le secret :
    Si i ≠ j ET secret[j] == essai[i] ET positions non traitées :
      → Incrémenter nbBadPlace
      → Marquer les positions comme traitées
      → Sortir de la boucle (break)
```

## 🐛 Résolution de bugs

### Problème résolu : Comptage incorrect des mal placés

**Symptôme** : Certaines couleurs mal placées n'étaient pas comptabilisées.

**Cause** : Les positions de l'essai n'étaient pas marquées comme "traitées", permettant une réutilisation incorrecte.

**Solution** : Ajout du tableau `traiteEssai[]` pour suivre les positions de l'essai déjà utilisées.

## 📱 Responsive Design

Le jeu s'adapte automatiquement aux différentes tailles d'écran :

- **Desktop** : Affichage complet avec grands pions (65px)
- **Mobile** : Pions réduits (52px), disposition verticale des contrôles

```css
@media (max-width: 600px) {
  /* Adaptations pour mobile */
}
```

## 🎯 Améliorations possibles

- [ ] Ajouter un système de score
- [ ] Implémenter des niveaux de difficulté (5 ou 6 couleurs)
- [ ] Sauvegarder l'historique des parties (localStorage)
- [ ] Ajouter un mode multijoueur
- [ ] Créer un système de hints/indices
- [ ] Ajouter des sons et effets sonores
- [ ] Implémenter un timer/chronomètre
- [ ] Statistiques de réussite

## 👨‍💻 Auteur

Projet développé dans le cadre d'un exercice de programmation web.

## 📄 Licence

Ce projet est libre d'utilisation à des fins éducatives.

## 🙏 Remerciements

- Inspiré du jeu **Mastermind** créé par Mordecai Meirowitz en 1970
- Design basé sur la charte graphique classique du jeu de société

---

<div align="center">

**Bon jeu ! 🎮**

Made with ❤️ and JavaScript

</div>
