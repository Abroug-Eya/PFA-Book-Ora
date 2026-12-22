# BOOK-ORA (ISSAT-BIB)

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JS-E34F26?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/Licence-MIT-blue.svg)

Plateforme académique complète de gestion de bibliothèque et de productivité étudiante conçue pour la communauté de l'**ISSAT Kasserine**. **BOOK-ORA (ISSAT-BIB)** réunit un catalogue de livres numériques, un système d'emprunt, un assistant interactif, un forum communautaire gamifié, un planificateur d'études et un tableau de bord d'administration.

---

## Fonctionnalités

### Portail Étudiant & Enseignant (`ISSAT_LIB/Front_end/User`)
- **Authentification & Profil** : Inscription selon le rôle (`student` / `professor`), connexion, gestion du profil, changement de mot de passe et réinitialisation par code OTP envoyé par e-mail via Nodemailer.
- **Bibliothèque Numérique & Dépôts** : Parcours des livres approuvés par catégorie, consultation des fiches détaillées, emprunt/retour de livres et soumission de nouveaux ouvrages/PDF pour validation par l'administrateur.
- **Assistant Chat-Ora** : Assistant interactif (`BIB Assistant`) permettant de rechercher dans le catalogue, vérifier la disponibilité des livres, obtenir des recommandations par catégorie ou humeur, consulter des informations sur les auteurs, estimer le temps de lecture et lancer des quiz.
- **Espace Communautaire** : Publication de messages, réponses imbriquées, statistiques de la communauté et classement (leaderboard) basé sur le score des contributeurs.
- **Planificateur d'Études (Planning)** : Suivi des tâches, notes rapides, sessions d'étude et séries (streaks), objectifs de lecture et calendrier d'événements (avec sauvegarde `localStorage` en mode hors ligne).

### Tableau de Bord Administrateur (`ISSAT_LIB/Front_end/Admin`)
- **Modération des Soumissions** : Notifications en temps réel pour les livres en attente et validation ou rejet des propositions.
- **Gestion du Catalogue & des Utilisateurs** : Ajout et suppression de livres, suivi des emprunts actifs et de l'historique des retours, graphiques analytiques et gestion des comptes utilisateurs.

---

## Stack Technique

| Couche | Technologies |
| :--- | :--- |
| **Back-end** | Node.js, Express 5, Mongoose, Multer, Bcryptjs, Nodemailer, dotenv, CORS |
| **Base de données** | MongoDB |
| **Front-end** | HTML5, CSS3, JavaScript (Vanilla) |
| **Tests** | Python, Selenium (`test_login.py`) |

---

## Structure du Projet

```text
PFA-Book-Ora/
├── ISSAT_LIB/
│   ├── Back_end/
│   │   ├── middleware/        # Middlewares d'authentification par session
│   │   ├── uploads/           # Couvertures et PDF uploadés (ignorés par Git)
│   │   ├── .env.example       # Modèle des variables d'environnement
│   │   ├── Auth.js            # Routes d'auth, profil, gestion utilisateurs et OTP e-mail
│   │   ├── BookRoutes.js      # Routes catalogue, upload et suppression de livres
│   │   ├── BorrowRoutes.js    # Routes d'emprunt et de retour
│   │   ├── Communityroutes.js # Routes publications, réponses et classement
│   │   ├── notification.js    # Notifications et approbation admin des livres
│   │   ├── plannerroutes.js   # Routes du planificateur d'études
│   │   ├── seedBooks.js       # Script d'initialisation du catalogue
│   │   └── server.js          # Point d'entrée Express et connexion MongoDB
│   └── Front_end/
│       ├── Admin/             # Interface administrateur (HTML, CSS, JS, images)
│       └── User/              # Portail utilisateur (HTML, CSS, JS, images)
├── test_login.py              # Suite de tests UI Selenium pour la connexion
├── LICENSE                    # Licence MIT
└── .gitignore
```

---

## Aperçu de l'API

| Préfixe | Rôle |
| :--- | :--- |
| `/api` | Inscription, connexion, mise à jour du profil, OTP mot de passe oublié et gestion des utilisateurs |
| `/books` | Catalogue approuvé, liste complète admin, dépôts utilisateurs et soumission de fichiers |
| `/borrows` | Emprunts, retours, statut d'un livre et historique par utilisateur |
| `/admin` | Notifications de livres en attente, approbation et rejet |
| `/community` | Publications, réponses imbriquées, statistiques et classement |

---

## Installation et Démarrage

### Prérequis
- [Node.js](https://nodejs.org/) (v18+ recommandé)
- [MongoDB](https://www.mongodb.com/) en local ou une URI MongoDB Atlas

### Configuration et lancement
1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/Abroug-Eya/PFA-Book-Ora.git
   cd PFA-Book-Ora/ISSAT_LIB/Back_end
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Configurer les variables d'environnement**
   ```bash
   cp .env.example .env
   ```
   Renseignez `.env` avec votre `MONGO_URI`, `PORT` (`3000` par défaut) et, si besoin, vos identifiants SMTP (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`) pour l'envoi des e-mails de bienvenue et de code OTP.

4. **Initialiser le catalogue de livres (optionnel)**
   ```bash
   node seedBooks.js
   ```

5. **Démarrer le serveur**
   ```bash
   npm start
   ```
   Ouvrez ensuite `http://localhost:3000/User/html/login.html` dans votre navigateur.

---

## Exécution des Tests UI de Connexion (Optionnel)

```bash
pip install selenium webdriver-manager
python test_login.py
```

Définissez les variables d'environnement `BASE_URL`, `TEST_USERNAME` et `TEST_PASSWORD` avant l'exécution pour tester la connexion valide sur votre instance locale.

---

## Équipe

Projet réalisé par des étudiants de l'**ISSAT Kasserine** :
- **Elies** — Développeur Full Stack
- **Dhia** — Développeur Full Stack
- **Eya** — Développeuse Front-end
- **Achref** — Développeur Front-end
- **Amin** — Développeur Front-end
- **Louay** — Développeur Front-end
- **Yakin** — Conception

---

## Licence

Ce projet est distribué sous licence [MIT](LICENSE).
