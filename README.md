# 🎮 Minecraft HTML - Version Améliorée

Une version web améliorée de Minecraft, entièrement développée en HTML, CSS et JavaScript vanilla. Jouez directement dans votre navigateur sans aucune installation!

## ✨ Fonctionnalités

### 🎨 Blocs Disponibles
- **Herbe** - Bloc de base pour créer des surfaces naturelles
- **Terre** - Parfait pour construire des fondations
- **Pierre** - Matériau solide pour les constructions
- **Bois** - Idéal pour les structures en bois
- **Sable** - Créez des plages et des déserts
- **Eau** - Ajoutez des rivières et des lacs (effet de transparence)
- **Lave** - Élément dangereux avec animation

### 🎯 Améliorations Principales
1. **Rendu 2D optimisé** avec effets de relief et d'ombre
2. **Système d'inventaire** avec 7 types de blocs différents
3. **Caméra déplaçable** avec zoom avant/arrière
4. **Monde procédural** généré au démarrage avec terrain, arbres et lac
5. **Interface utilisateur intuitive** avec HUD et barre d'inventaire
6. **Effets visuels** : soleil, nuages, animations
7. **Affichage FPS** pour le monitoring des performances
8. **Design responsive** adapté aux différentes tailles d'écran

## 🎮 Comment Jouer

### Lancement
1. Ouvrez le fichier `minecraft.html` dans votre navigateur web
2. Cliquez sur "Commencer à Jouer"
3. Commencez à construire!

### Contrôles

#### Souris
- **Clic gauche** : Placer un bloc à la position du curseur
- **Clic droit** : Détruire/supprimer un bloc

#### Clavier
- **Flèches directionnelles** : Déplacer la caméra (haut, bas, gauche, droite)
- **+ / -** : Zoom avant / Zoom arrière
- **1 à 7** : Sélection rapide des blocs (1=Herbe, 2=Terre, etc.)
- **R** : Réinitialiser la position et le zoom de la caméra

## 🏗️ Architecture Technique

### Structure du Projet
```
fluffy-octo-palm-tree/
├── minecraft.html     # Fichier principal du jeu
└── README.md         # Cette documentation
```

### Technologies Utilisées
- **HTML5 Canvas** pour le rendu graphique 2D
- **JavaScript ES6+** pour la logique du jeu
- **CSS3** pour l'interface utilisateur

### Système de Coordonnées
- Grille mondiale basée sur des coordonnées entières (x, y)
- Système de caméra avec translation et zoom
- Conversion automatique entre coordonnées écran et monde

### Performance
- Rendu optimisé : seuls les blocs visibles sont dessinés
- Boucle de jeu avec `requestAnimationFrame` pour 60 FPS
- Gestion efficace de la mémoire avec stockage par dictionnaire

## 🚀 Fonctionnalités Futures Possibles

- [ ] Mode survie avec vie et ennemis
- [ ] Sauvegarde/chargement du monde
- [ ] Multijoueur en temps réel
- [ ] Plus de types de blocs (diamant, or, etc.)
- [ ] Système de craft
- [ ] Cycle jour/nuit complet
- [ ] Sons et musique
- [ ] Mode créatif vs survie
- [ ] Génération de terrain plus complexe

## 📝 Notes de Développement

### Version Actuelle
- Version : 1.0.0
- Date : Décembre 2025
- Statut : Stable

### Compatibilité Navigateurs
- ✅ Chrome/Edge (recommandé)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

### Exigences
- Navigateur web moderne avec support HTML5 Canvas
- JavaScript activé
- Résolution minimale : 800x600

## 📄 Licence

Ce projet est un prototype éducatif open-source. Utilisez-le librement pour apprendre et vous amuser!

## 🤝 Contribution

Les contributions sont les bienvenues! N'hésitez pas à:
1. Fork le projet
2. Créer une branche pour votre fonctionnalité
3. Commit vos changements
4. Ouvrir une Pull Request

## 🎓 Apprentissage

Ce projet est excellent pour apprendre:
- La manipulation du Canvas HTML5
- La gestion d'événements JavaScript
- Les systèmes de coordonnées 2D
- L'optimisation des performances de rendu
- La création de jeux en JavaScript vanilla

---

**Amusez-vous bien et construisez des créations incroyables! 🏰**