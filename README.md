# Mintonette-Cup

Mintonette-Cup est une application web développée avec Vue.js 3 et Node.js. Le projet repose sur une architecture séparant le frontend et le backend afin de structurer les différentes parties de l'application.

Le frontend utilise Vue.js pour l'interface utilisateur, tandis que le backend s'appuie sur Express.js pour gérer les requêtes et les échanges avec la base de données PostgreSQL.

**État du projet :** En cours de développement.

---

## Architecture du projet

Le projet est organisé en deux parties principales :

- **Frontend :** application développée avec Vue.js 3 et Vite.
- **Backend :** serveur Node.js utilisant Express.js et PostgreSQL.

```text
Mintonette-Cup/
│
├── frontend/
│   └── ...
│
├── backend/
│   └── ...
│
├── public/
│   └── ...
│
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## Technologies utilisées

| Domaine                  | Technologies                    |
| ------------------------ | ------------------------------- |
| Frontend                 | Vue.js 3, Vite                  |
| Gestion d'état           | Pinia                           |
| Routage                  | Vue Router                      |
| Backend                  | Node.js, Express.js             |
| Base de données          | PostgreSQL                      |
| Communication HTTP       | Axios                           |
| Authentification         | JWT, Passport, Google OAuth 2.0 |
| Visualisation de données | Chart.js, Vue-Chart.js          |
| Interface utilisateur    | Vuetify                         |
| Internationalisation     | Vue I18n                        |
| Documentation API        | Swagger                         |
| Gestion des emails       | Nodemailer                      |
| Outils                   | Git, npm                        |

---

## Installation

### Prérequis

- Node.js (version 20.19 ou supérieure, ou 22.12 ou supérieure).
- npm.
- PostgreSQL.

### 1. Récupérer le projet

```bash
git clone https://github.com/Natan90/Mintonette-Cup.git
cd Mintonette-Cup
```

### 2. Installer les dépendances

```bash
npm install
```

### 3. Configurer l'environnement

Le projet utilise dotenv pour la gestion des variables d'environnement.

Configurer les fichiers d'environnement nécessaires au fonctionnement du frontend et du backend, notamment pour la connexion à la base de données et les services externes.

Ne jamais publier les identifiants ou clés secrètes dans le dépôt GitHub.

### 4. Lancer le projet

```bash
npm run dev
```

Cette commande démarre simultanément :

- Le serveur backend Node.js / Express.
- Le serveur de développement frontend Vite.

### 5. Compiler pour la production

```bash
npm run build
```

Cette commande génère les fichiers optimisés du frontend dans le dossier `dist/`.

Pour prévisualiser la version compilée :

```bash
npm run preview
```

---

## Compétences techniques mobilisées

Ce projet permet notamment de travailler sur :

- Le développement d'une application web fullstack.
- La séparation entre frontend et backend.
- La conception et l'utilisation d'une API avec Express.js.
- La gestion d'une base de données PostgreSQL.
- La gestion des états avec Pinia.
- La navigation avec Vue Router.
- L'authentification et la gestion des accès.
- L'intégration de bibliothèques et de services externes.

---

## Dépôt GitHub

[Consulter le dépôt Mintonette-Cup](https://github.com/Natan90/Mintonette-Cup)
