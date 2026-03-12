# 📝 Commandes Git pour pousser le projet sur GitHub

## 🚀 Étapes à suivre

### 1. Initialiser Git (si ce n'est pas déjà fait)
```bash
git init
```

### 2. Ajouter tous les fichiers
```bash
git add .
```

### 3. Créer le premier commit
```bash
git commit -m "Initial commit - Système de gestion de vente de fleurs avec Neo4j"
```

### 4. Ajouter le repository distant
```bash
git remote add origin https://github.com/hanaems/Gestion-vente-fleurs-NEO4J.git
```

### 5. Vérifier la branche principale
```bash
git branch -M main
```

### 6. Pousser le code sur GitHub
```bash
git push -u origin main
```

## ⚠️ Si le repository existe déjà sur GitHub

Si tu as déjà créé le repository sur GitHub et qu'il contient des fichiers (README, LICENSE, etc.), tu devras d'abord récupérer ces fichiers :

```bash
git pull origin main --allow-unrelated-histories
```

Puis pousser tes modifications :

```bash
git push -u origin main
```

## 🔄 Pour les mises à jour futures

Après avoir modifié des fichiers :

```bash
# Voir les fichiers modifiés
git status

# Ajouter les fichiers modifiés
git add .

# Créer un commit avec un message descriptif
git commit -m "Description de tes modifications"

# Pousser sur GitHub
git push
```

## 📋 Commandes utiles

```bash
# Voir l'historique des commits
git log

# Voir les différences
git diff

# Voir les branches
git branch

# Créer une nouvelle branche
git checkout -b nom-de-la-branche

# Revenir à la branche main
git checkout main
```

## ✅ Vérification

Après avoir poussé, vérifie que tout est bien sur GitHub :
https://github.com/hanaems/Gestion-vente-fleurs-NEO4J

## 🎯 Fichiers qui seront ignorés (grâce à .gitignore)

- `node_modules/` - Dépendances npm
- `.env` - Variables d'environnement sensibles
- `.vscode/` - Configuration IDE
- Fichiers de logs

## 💡 Conseils

1. **Ne jamais commiter le fichier .env** - Il contient des informations sensibles
2. **Utiliser .env.example** - Pour montrer la structure sans exposer les secrets
3. **Écrire des messages de commit clairs** - Décris ce que tu as modifié
4. **Commiter régulièrement** - Petits commits fréquents plutôt qu'un gros commit
