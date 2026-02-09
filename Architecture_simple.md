# Architecture simple du projet Dev Web

Résumé très simple expliquant l'architecture générale, comment le front-end est relié au back-end et comment les langages collaborent. Ensuite un focus sur la page "Ticket / Support" (front, controller, back, DB).

## Arborescence principale (extrait)
- `frontend/` : application frontend (HTML, CSS, JS, Vite, Tailwind)
- `backend/` : application backend (CodeIgniter / PHP)
  - `app/Controllers/` : controllers (logic côté serveur)
  - `app/Models/` : models (accès DB)
  - `public/` : point d'entrée web (index.php, assets)
- `docker/`, `docker-compose.yml` : configuration d'exécution (optionnel)
- `env`, `composer.json`, `package.json` : config d'environnement et dépendances

## Structure détaillée du projet

```
projet/
│
├── frontend/                          # Application Frontend
│   ├── src/                           # Code source frontend
│   │   ├── components/                # Composants réutilisables
│   │   │   ├── Ticket/
│   │   │   │   ├── TicketList.js      # Liste des tickets
│   │   │   │   ├── TicketForm.js      # Formulaire création ticket
│   │   │   │   ├── TicketDetail.js    # Détails d'un ticket
│   │   │   │   └── MessageForm.js     # Formulaire ajout message
│   │   │   ├── Support/
│   │   │   └── ...
│   │   ├── pages/                     # Pages de l'application
│   │   │   ├── Home.js
│   │   │   ├── Tickets.js
│   │   │   └── Support.js
│   │   ├── services/                  # Services API
│   │   │   ├── api.js                 # Configuration axios/fetch
│   │   │   ├── ticketService.js       # Appels API tickets
│   │   │   └── authService.js         # Authentification
│   │   ├── styles/                    # Styles CSS/Tailwind
│   │   └── main.js                    # Point d'entrée
│   ├── public/                        # Fichiers statiques
│   │   └── index.html                 # Page HTML principale
│   ├── package.json                   # Dépendances npm
│   ├── vite.config.js                 # Configuration Vite
│   └── tailwind.config.js             # Configuration Tailwind
│
├── backend/                           # Application Backend (CodeIgniter)
│   ├── app/
│   │   ├── Controllers/               # Contrôleurs
│   │   │   ├── TicketController.php   # Gestion des tickets
│   │   │   ├── MessageController.php  # Gestion des messages
│   │   │   ├── AuthController.php     # Authentification
│   │   │   └── ...
│   │   ├── Models/                    # Modèles (accès DB)
│   │   │   ├── TicketModel.php        # CRUD tickets
│   │   │   ├── MessageModel.php       # CRUD messages
│   │   │   ├── UserModel.php          # CRUD users
│   │   │   └── ...
│   │   ├── Config/                    # Configuration
│   │   │   ├── Routes.php             # Définition des routes API
│   │   │   ├── Database.php           # Config connexion DB
│   │   │   └── ...
│   │   ├── Database/                  # Migrations & Seeds
│   │   │   ├── Migrations/            # Schéma DB (versions)
│   │   │   │   ├── 2025-01-01-create_users.php
│   │   │   │   ├── 2025-01-02-create_tickets.php
│   │   │   │   └── 2025-01-03-create_messages.php
│   │   │   └── Seeds/                 # Données de test
│   │   └── Views/                     # (optionnel si API pure)
│   ├── public/                        # Point d'entrée web
│   │   ├── index.php                  # Bootstrap CodeIgniter
│   │   └── .htaccess                  # Réécriture URL
│   ├── writable/                      # Logs, cache, sessions
│   ├── composer.json                  # Dépendances PHP
│   └── env                            # Variables d'environnement
│
├── docker/                            # Configuration Docker
│   ├── nginx/
│   │   └── nginx.conf                 # Config serveur web
│   └── php/
│       └── Dockerfile                 # Image PHP-FPM
│
├── docker-compose.yml                 # Orchestration services
├── setup-podman.sh                    # Script Podman alternatif
└── README.md                          # Documentation
```

### Flux de données dans l'arborescence

**Frontend → Backend :**
- `frontend/src/services/ticketService.js` → appel HTTP → `backend/app/Controllers/TicketController.php`

**Backend → Database :**
- `TicketController.php` → utilise → `backend/app/Models/TicketModel.php` → requête SQL → Base de données

**Backend → Frontend :**
- `TicketModel.php` → retourne données → `TicketController.php` → JSON → `ticketService.js` → mise à jour UI

## Vue d'ensemble des composants et langages
- Front-end (dans `frontend/`) :
  - HTML / CSS / JS (React/Vue non précisé ; bundler Vite) — affiche l'UI, gère interactions utilisateur.
  - Tailwind / postcss pour le style.
  - Pendant le développement, Vite fournit un serveur dev ; en production, les fichiers build sont servis depuis `frontend/dist` ou intégrés au backend.
- Back-end (dans `backend/`) :
  - PHP avec CodeIgniter — reçoit requêtes HTTP, exécute la logique métier, utilise Controllers/Models.
  - Composer gère les dépendances PHP.
- Base de données : MySQL/MariaDB ou similaire (connexion via la config DB de CodeIgniter dans `app/Config/` ou `env`).
- Communication entre front et back :
  - Requêtes HTTP (fetch / XHR / axios) vers des endpoints API exposés par le backend (routes CodeIgniter).
  - Authentification : sessions PHP ou jetons (JWT) selon l'implémentation. Cookies ou Authorization header.
- Environnements et orchestration : docker / docker-compose ou Podman (présents dans le repo) pour lancer DB, PHP-FPM, nginx, etc.

## Comment les langages travaillent ensemble (schéma simple)
1. L'utilisateur interagit avec l'interface (HTML + JS).
2. Le JS envoie une requête HTTP au backend (ex : `POST /api/tickets`).
3. Le backend (PHP / CodeIgniter) reçoit la requête dans un Controller.
4. Le Controller utilise un Model pour lire/écrire dans la DB.
5. La DB (MySQL) répond ; le Model renvoie les résultats au Controller.
6. Le Controller renvoie une réponse JSON au frontend.
7. Le frontend met à jour l'interface avec les données reçues.

## Page Ticket / Support — flux détaillé
### Vue frontend (UI)
- Composants typiques : formulaire de création de ticket, liste des tickets, vue d'un ticket (messages), champ de réponse.
- Actions utilisateur :
  - Créer un ticket -> le frontend valide les champs puis envoie `POST /api/tickets` avec les données.
  - Voir la liste -> frontend fait `GET /api/tickets` et affiche les résultats.
  - Ouvrir un ticket -> `GET /api/tickets/{id}` retourne ticket + messages.
  - Répondre / ajouter message -> `POST /api/tickets/{id}/messages`.
- Auth : l'utilisateur envoie soit un cookie de session soit un token dans l'entête Authorization.

### Backend (Controller / Model)
- Controller (ex. `TicketController`) :
  - Méthodes typiques : index() (GET liste), show($id) (GET), create() (POST), addMessage($id) (POST).
  - Valide les entrées (champs obligatoires, longueur, authentification).
  - Appelle les Models correspondants pour lire/écrire en DB.
- Models (ex. `TicketModel`, `MessageModel`) :
  - Définissent les interactions avec les tables (insert, update, select, relations).
  - Utilisent le query builder de CodeIgniter ou des requêtes préparées.
- Exemple d'appels :
  - Création ticket : Controller reçoit POST -> TicketModel->insert({user_id, title, description, status}) -> renvoie id.
  - Ajout message : MessageModel->insert({ticket_id, user_id, content, created_at}).

### Pourquoi un filtre (SupportFilter) pour le Support/Tickets ?

**Rôle du filtre :**
Le `SupportFilter` est un middleware qui s'exécute **AVANT** que le Controller traite la requête. Il permet de centraliser la logique de sécurité et de contrôle d'accès.

**Problématique :**
- Les tickets contiennent des données sensibles (problèmes clients, informations personnelles).
- Un utilisateur ne doit pas pouvoir voir/modifier les tickets d'autres utilisateurs.
- Les admins/support doivent avoir accès à tous les tickets.
- Le code de vérification doit être réutilisable sur plusieurs routes.

**Comment ça fonctionne :**

1. **Vérification du rôle** :
   - Le filtre récupère le `user_id` et le `user_role` depuis la session.
   - Si le rôle de l'utilisateur est dans la liste autorisée (ex: `admin`, `support`), l'accès est accordé immédiatement.

2. **Vérification de propriété (owner)** :
   - Si l'utilisateur n'est pas admin mais que la route autorise le `owner` (propriétaire du ticket).
   - Le filtre extrait l'ID du ticket depuis l'URL ou le body de la requête.
   - Il interroge la DB via `SupportService` pour vérifier si `user_id` du ticket correspond à l'utilisateur connecté.
   - Si oui → accès autorisé, sinon → 403 Forbidden.

3. **Refus d'accès** :
   - Si aucune condition n'est remplie, retourne une erreur 403 (Accès refusé).

**Exemple d'utilisation dans Routes.php :**
```php
// Seul l'admin ou le support peuvent lister tous les tickets
$routes->get('tickets', 'TicketController::index', ['filter' => 'support:admin,support']);

// L'admin, le support OU le propriétaire peuvent voir un ticket spécifique
$routes->get('tickets/(:num)', 'TicketController::show/$1', ['filter' => 'support:admin,support,owner']);

// Seul le propriétaire peut créer un message sur son ticket
$routes->post('tickets/(:num)/messages', 'TicketController::addMessage/$1', ['filter' => 'support:owner']);
```

**Avantages :**
- **Sécurité centralisée** : pas besoin de répéter les vérifications dans chaque méthode du Controller.
- **Maintenabilité** : modifier les règles d'accès à un seul endroit.
- **Réutilisabilité** : le même filtre peut être appliqué sur plusieurs routes avec des arguments différents.
- **Séparation des responsabilités** : le Controller se concentre sur la logique métier, pas sur la sécurité.

### Base de données (schéma simplifié)
- Table `users` : id, name, email, password_hash, role, created_at
- Table `tickets` : id, user_id, title, description, status, created_at, updated_at
- Table `messages` : id, ticket_id, user_id, content, created_at
- Indexes/contraintes : clé étrangère messages.ticket_id -> tickets.id, tickets.user_id -> users.id

### Exemple de requêtes HTTP (simplifié)
- GET /api/tickets -> liste des tickets (JSON)
- GET /api/tickets/{id} -> détails du ticket + messages
- POST /api/tickets { title, description } -> créer ticket
- POST /api/tickets/{id}/messages { content } -> ajouter message

### Sécurité et validation
- Validation côté frontend (UX) et côté backend (obligatoire).
- Protection contre CSRF si sessions/cookies utilisés.
- Paramètres d'entrées nettoyés et requêtes préparées pour éviter les injections SQL.
- Contrôles d'accès : vérifier que l'utilisateur peut voir / modifier le ticket.

## Déploiement / Exécution locale (remarques)
- Utiliser `docker-compose` / Podman pour lancer les services (DB, PHP, nginx).
- Configurer `.env` pour les accès DB et les clés secrètes.
- Builder le frontend (Vite) pour production et servir les fichiers statiques via le backend ou un serveur statique.

## Conclusion
Ce document donne une vue d'ensemble simple : le frontend (HTML/JS/Tailwind, Vite) communique par HTTP avec le backend (PHP/CodeIgniter). Le backend exécute la logique, utilise des Models pour accéder à la DB (MySQL). Pour la page Ticket/Support, le flux est : formulaire JS -> endpoint Controller -> Model -> DB -> Controller -> JSON -> frontend.

--
Fichier généré : `Architecture_simple.md`
