# 🌸 Gestion Vente Fleurs - Neo4j

Système de gestion de vente de fleurs avec base de données graphe Neo4j.

## 📋 Description

Application web complète pour la gestion d'une boutique de fleurs en ligne avec :
- Interface client pour acheter des bouquets et fleurs
- Interface administrateur pour gérer les produits, clients et ventes
- Base de données Neo4j pour stocker les relations entre entités
- Système d'authentification JWT
- Panier d'achat dynamique
- Création de bouquets personnalisés
- Graphiques analytiques pour les statistiques de vente

## 🚀 Technologies Utilisées

- **Backend**: Node.js + Express
- **Base de données**: Neo4j (base de données graphe)
- **Authentification**: JWT (JSON Web Tokens)
- **Sécurité**: Bcrypt pour le hachage des mots de passe
- **Frontend**: HTML5, CSS3, JavaScript vanilla

## 📦 Installation

### Prérequis

- Node.js (v14 ou supérieur)
- Neo4j Desktop installé et démarré
- npm ou yarn

### Étapes d'installation

1. **Cloner le repository**
```bash
git clone https://github.com/hanaems/Gestion-vente-fleurs-NEO4J.git
cd Gestion-vente-fleurs-NEO4J
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Configurer les variables d'environnement**

Créer un fichier `.env` à la racine du projet :
```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=votre_mot_de_passe
JWT_SECRET=votre_secret_jwt_changez_moi
```

4. **Démarrer Neo4j Desktop**

Assurez-vous que Neo4j Desktop est lancé et qu'une base de données est active.

5. **Lancer le serveur**
```bash
node server.js
```

Le serveur démarre sur `http://localhost:3000`

## 👤 Comptes par défaut

### Administrateur
- **Email**: `admin@fleurs.com`
- **Mot de passe**: `admin123`

Le compte admin est créé automatiquement au premier démarrage du serveur.

## 🎯 Fonctionnalités

### Pour les Clients
- ✅ Inscription et connexion
- ✅ Navigation dans le catalogue de fleurs et bouquets
- ✅ Recherche et filtrage par prix et catégorie
- ✅ Ajout au panier
- ✅ Création de bouquets personnalisés
- ✅ Validation de commande avec choix d'emballage
- ✅ Suivi des commandes
- ✅ Gestion du profil

### Pour les Administrateurs
- ✅ Gestion des produits (fleurs et bouquets)
- ✅ Gestion des clients
- ✅ Gestion des ventes
- ✅ Modification du statut des commandes
- ✅ Graphiques analytiques (top clients, produits, fleurs)
- ✅ Filtrage avancé par stock et prix

## 📊 Structure de la Base de Données

### Nœuds (Nodes)
- **Client**: Utilisateurs clients
- **Admin**: Administrateurs
- **Produit**: Fleurs et bouquets
- **Vente**: Commandes

### Relations
- `(Client)-[:ACHETE]->(Produit)` - Historique des achats
- `(Client)-[:PANIER]->(Produit)` - Panier temporaire
- `(Vente)-[:IMPLIQUE]->(Client)` - Lien vente-client

## 🗂️ Structure du Projet

```
📦 Gestion-vente-fleurs-NEO4J
├── 📁 public/              # Fichiers frontend
│   ├── 📁 videos/          # Images et médias
│   ├── admin-*.html        # Pages administrateur
│   ├── *.html              # Pages client
│   ├── cart-global.js      # Panier global
│   └── *.js                # Scripts utilitaires
├── .env                    # Variables d'environnement (à créer)
├── .gitignore             # Fichiers ignorés par Git
├── package.json           # Dépendances npm
├── server.js              # Serveur Express + API
└── README.md              # Documentation
```

## 🔐 Sécurité

- Mots de passe hachés avec bcrypt
- Authentification JWT avec expiration 24h
- Protection des routes admin
- Validation des données côté serveur
- Sessions Neo4j correctement fermées

## 📱 Pages Principales

### Client
- `/landing.html` - Page d'accueil
- `/auth.html` - Connexion/Inscription
- `/dashboard.html` - Tableau de bord client
- `/bouquet.html` - Catalogue de bouquets
- `/fleurs-client.html` - Catalogue de fleurs
- `/custom-bouquet.html` - Créer un bouquet personnalisé
- `/orders.html` - Mes commandes
- `/profile.html` - Mon profil

### Admin
- `/admin-auth.html` - Connexion admin
- `/admin-dashboard.html` - Tableau de bord admin
- `/bouquets.html` - Gestion des bouquets
- `/fleurs.html` - Gestion des fleurs
- `/clients.html` - Gestion des clients
- `/ventes.html` - Gestion des ventes
- `/graph.html` - Graphiques analytiques

## 🛠️ API Endpoints

### Authentification
- `POST /api/auth/register` - Inscription client
- `POST /api/auth/login` - Connexion client
- `POST /api/auth/admin/login` - Connexion admin

### Produits
- `GET /api/products/public` - Liste publique des produits
- `GET /api/products` - Liste des produits (authentifié)
- `POST /api/products` - Créer un produit (admin)
- `PUT /api/products/:id` - Modifier un produit (admin)
- `DELETE /api/products/:id` - Supprimer un produit (admin)

### Panier
- `POST /api/panier/add` - Ajouter au panier
- `GET /api/panier` - Voir le panier
- `PUT /api/panier/:produitId` - Modifier quantité
- `DELETE /api/panier` - Vider le panier
- `POST /api/panier/checkout` - Valider la commande

### Ventes
- `GET /api/ventes` - Liste des ventes (admin)
- `GET /api/ventes/client` - Mes commandes (client)
- `GET /api/ventes/:venteId/details` - Détails commande (client)
- `GET /api/admin/ventes/:venteId/details` - Détails commande (admin)
- `PUT /api/admin/ventes/:venteId/status` - Modifier statut (admin)

### Analytics
- `GET /api/analytics/top-comparison` - Statistiques comparatives

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📄 Licence

Ce projet est sous licence MIT.

## 👨‍💻 Auteur

**Hanae**
- GitHub: [@hanaems](https://github.com/hanaems)

## 🙏 Remerciements

Merci d'utiliser ce système de gestion de vente de fleurs !

---

*Développé avec ❤️ et Neo4j*
