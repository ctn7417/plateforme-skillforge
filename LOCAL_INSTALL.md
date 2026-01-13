# Installation locale (PC)

Ce livrable est une interface web statique (HTML/CSS/JS). Vous pouvez l’installer localement sans dépendances serveur.

## Prérequis

- Un navigateur web récent (Chrome, Firefox, Edge, Safari)
- Optionnel : Python 3 **ou** Node.js pour lancer un petit serveur local

## Option 1 — Ouvrir directement le fichier

1. Téléchargez ou clonez le dépôt sur votre PC.
2. Ouvrez le fichier `index.html` dans votre navigateur.

> Cette option fonctionne dans la plupart des cas. Si certaines ressources ne se chargent pas, utilisez l’option 2.

## Option 2 — Démarrer un serveur local (recommandé)

### Avec Python 3

```bash
cd /chemin/vers/plateforme-skillforge
python -m http.server 8000
```

Puis ouvrez : http://localhost:8000

### Avec Node.js (serveur statique)

```bash
cd /chemin/vers/plateforme-skillforge
npx serve .
```

Puis ouvrez l’URL affichée dans le terminal.

## Personnaliser le livrable

- **Contenus** : modifiez les fichiers dans `src/content` et `src/data`.
- **Styles** : modifiez `src/styles.css`.
- **Composants UI** : modifiez les fichiers dans `src/components`.

## Dépannage rapide

- **Page blanche** : vérifiez que `index.html` est bien ouvert à la racine du projet.
- **Ressources non chargées** : préférez l’option serveur local.
- **Cache navigateur** : faites un rechargement forcé (Ctrl/Cmd + Shift + R).
