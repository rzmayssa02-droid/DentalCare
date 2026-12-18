# DentalCare

## Présentation

DentalCare est une application web en cours de développement avec Symfony, destinée à la gestion d'un cabinet dentaire et à la réservation de rendez-vous en ligne.

Le projet est réalisé dans le cadre de la matière Développement des applications sécurisées.

## Équipe

| Nom et prénom | Classe |
|---|---|
| Rzouga Mayssa | ING4-J-F |
| Ben Rhouma Ahmed | ING4-J-F |

**Année universitaire** — 2026-2027

## Technologies

- PHP 8.5
- Symfony 7.4 LTS
- Doctrine ORM
- MariaDB
- Twig
- Composer
- XAMPP
- Git et GitHub
- PHPUnit

## Fonctionnalités prévues

### Visiteur

- Consulter les soins dentaires.
- Rechercher et filtrer les soins.
- S'inscrire et se connecter.

### Patient

- Consulter et modifier son profil.
- Choisir un dentiste.
- Consulter les créneaux disponibles.
- Réserver un rendez-vous.
- Consulter et annuler ses réservations.

### Dentiste

- Consulter son planning.
- Gérer ses disponibilités.
- Consulter les informations des rendez-vous.
- Signaler une indisponibilité.

### Administrateur

- Gérer les catégories et les soins.
- Gérer les photos des soins.
- Gérer les dentistes et les patients.
- Gérer les réservations et leurs statuts.
- Consulter les statistiques.

### Notifications

Envoi automatique d'un email au patient lors de la confirmation,
du refus ou de l'annulation administrative d'une réservation.

## Répartition prévisionnelle des tâches

| Mayssa Rzouga | Ahmed Ben Rhouma |
|---|---|
| Initialisation du projet Symfony | Gestion des catégories |
| Authentification et autorisations | Gestion des soins |
| Gestion des utilisateurs | Upload des images |
| Gestion des dentistes | Recherche et filtrage |
| Gestion des réservations | Gestion des disponibilités |
| Prévention des conflits horaires | Planning des dentistes |
| Notifications par email | Dashboard et statistiques |

La conception, l'intégration des interfaces, les tests et la
documentation finale sont réalisés conjointement.

## Installation

### Prérequis

- PHP 8.4.1 minimum pour les dépendances de développement actuelles
- Composer
- Symfony CLI
- Git
- MariaDB avec l'extension PHP pdo_mysql

### 1. Cloner le dépôt

```bash
git clone https://github.com/rzmayssa02-droid/DentalCare.git
cd DentalCare
```

### 2. Installer les dépendances

```bash
composer install
```

### 3. Configurer la base de données

Démarrer MariaDB depuis XAMPP.

Créer une base de données nommée `dentalcare` et un utilisateur
local disposant des permissions nécessaires.

Créer un fichier `.env.local` à la racine du projet et adapter
les paramètres de connexion à son environnement.

```dotenv
DATABASE_URL="mysql://dentalcare_user:CHANGE_ME@127.0.0.1:3306/dentalcare?serverVersion=10.4.32-MariaDB&charset=utf8mb4"
```

Remplacer le mot de passe fictif et adapter la version de MariaDB
à celle installée localement.

Le fichier `.env.local` ne doit jamais être publié sur GitHub.

### 4. Vérifier la connexion

```bash
php bin/console dbal:run-sql "SELECT DATABASE(), VERSION()"
```

### 5. Appliquer les migrations

Lorsque les migrations seront disponibles, exécuter :

```bash
php bin/console doctrine:migrations:migrate
```

### 6. Démarrer le serveur

```bash
symfony server:start -d
symfony open:local
```

## Sécurité prévue

- Authentification et gestion des rôles.
- Hachage des mots de passe.
- Contrôle des autorisations côté serveur.
- Protection contre les injections SQL, XSS et CSRF.
- Validation des données et des fichiers importés.
- Contrôle des accès aux réservations et aux profils.
- Gestion des informations confidentielles.

## Documentation

- [Cahier des charges](docs/cahier_des_charges.pdf)
- [Diagramme de cas d'utilisation](docs/diagramme_cas_utilisation.pdf)
- [Diagramme de classes](docs/diagramme_classes.pdf)

## Avancement

- [x] Analyse des besoins
- [x] Cahier des charges
- [x] Diagramme de cas d'utilisation
- [x] Diagramme de classes
- [x] Création du dépôt GitHub
- [x] Initialisation du projet Symfony
- [x] Configuration et vérification de la connexion MariaDB en local
- [ ] Création des entités et des relations
- [ ] Migrations de la base de données
- [ ] Authentification et gestion des rôles
- [ ] Développement des CRUD
- [ ] Développement des interfaces
- [ ] Gestion des réservations
- [ ] Notifications par email
- [ ] Dashboard et statistiques
- [ ] Tests et validation de la sécurité
- [ ] Préparation de la démonstration finale