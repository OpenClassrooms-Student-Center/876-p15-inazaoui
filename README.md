# Ina Zaoui — Portfolio Photographe & Gestion des Invités

![PHP](https://img.shields.io/badge/PHP-%3E%3D8.5-777BB4?logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-7.4-000000?logo=symfony&logoColor=white)
![Doctrine ORM](https://img.shields.io/badge/Doctrine_ORM-3.2-FC6A31?logo=doctrine&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=github-actions&logoColor=white)

Application web développée avec **Symfony 7.4** pour le portfolio de la photographe **Ina Zaoui**. Elle permet d'exposer ses œuvres classées par albums ainsi que celles d'artistes invités, tout en offrant un espace d'administration dédié à la gestion des médias, des albums et des comptes invités.

Cette application s'inscrit dans le cadre du projet 15 de la formation Openclassrooms : **Développeur d'applications PHP Symfony**. Ce projet, intitulé **Refactorisez le code d'un site pour l'optimiser**, vise à mettre en pratique les compétences acquises tout au long de la formation, notamment en matière de qualité de code, de sécurité, d'optimisation des performances et d'intégration continue.

---

## Sommaire

- [1. Présentation & Fonctionnalités](#1-présentation--fonctionnalités)
- [2. Prérequis](#2-prérequis)
- [3. Installation & Configuration](#3-installation--configuration)
- [4. Usage](#4-usage)
- [5. Tests & Qualité de code](#5-tests--qualité-de-code)
- [6. Architecture & Choix d'implémentation](#6-architecture--choix-dimplémentation)
- [7. Intégration Continue (CI/CD)](#7-intégration-continue-cicd)

---

## 1. Présentation & Fonctionnalités

### Front-office (Site public)

- **Accueil (`/`)** : Page de présentation du portfolio.
- **Portfolio (`/portfolio/{id}`)** : Galerie des médias de l'administrateur, filtrable par album.
- **Invités (`/guests`)** : Liste des artistes invités actifs (non révoqués) avec le décompte de leurs médias.
- **Fiche invité (`/guest/{id}`)** : Page dédiée à un invité actif affichant sa description et ses médias.
- **À propos (`/about`)** : Page de biographie / présentation.

### Back-office (Espace de gestion)

- **Authentification (`/login`, `/logout`)** : Connexion sécurisée par formulaire avec protection CSRF et vérification du statut de révocation du compte.
- **Gestion des médias (`/admin/media`)** :
    - Accessible aux rôles `ROLE_USER` (invités : voient et gèrent uniquement leurs propres médias) et `ROLE_ADMIN` (voit tous les médias, peut filtrer par utilisateur via `?userId=`, et attribuer un média à un utilisateur ou un album).
    - Pagination configurable (`MEDIA_PER_PAGE`), validation des uploads (poids max, types MIME autorisés, détection d'images corrompues) et suppression physique automatique des fichiers.
- **Gestion des albums (`/admin/album`)** _(réservé `ROLE_ADMIN`)_ : Liste, création, modification et suppression d'albums.
- **Gestion des invités (`/admin/guest`)** _(réservé `ROLE_ADMIN`)_ : Liste paginée (`GUESTS_PER_PAGE`), création, édition, révocation/réactivation d'accès (`toggle-revoke`) et suppression en cascade des invités et de leurs médias.

### Stack technique

- **Backend** : PHP >= 8.5, Symfony 7.4 (`framework-bundle`, `security-bundle`, `form`, `validator`, `monolog-bundle`)
- **Base de données** : MySQL 8.0 (`utf8mb4`) avec Doctrine ORM 3.2, Doctrine DBAL 3 et Doctrine Migrations 3.3
- **Frontend** : Twig 3, Symfony AssetMapper (`importmap.php`), Bootstrap 5.3 & Popper.js 2.11 (sans build Node.js)
- **Qualité & Tests** : PHPUnit 11.5, PHPStan 2.3 (niveau 6 + extensions Symfony & Doctrine), PHP CS Fixer 3.95

---

## 2. Prérequis

Assurez-vous de disposer des outils suivants sur votre machine :

- **PHP** : `>= 8.5`
- **Extensions PHP requises** : `ctype`, `iconv`, `mbstring`, `xml`, `intl`, `pdo_mysql`, `zip` (et `fileinfo` / `gd` pour la validation des images uploadées)
- **SGBD** : MySQL `8.0` (ou compatible `serverVersion=8` avec encodage `utf8mb4`)
- **Composer** : `2.x`
- **Symfony CLI** _(recommandé pour le serveur local)_ : [symfony.com/download](https://symfony.com/download)

---

## 3. Installation & Configuration

1. **Cloner le dépôt**

    ```bash
    git clone <url-du-depot> <dossier-du-projet>
    cd <dossier-du-projet>
    ```

2. **Installer les dépendances PHP**

    ```bash
    composer install
    ```

    > Le script `auto-scripts` de Composer exécute automatiquement `cache:clear`, `assets:install` et `importmap:install`.

3. **Configurer les variables d'environnement**

    Créez un fichier `.env.local` à la racine du projet à partir des valeurs de `.env` et adaptez-le à votre environnement local :

    ```dotenv
    APP_ENV=dev

    # Connexion MySQL 8
    DATABASE_URL="mysql://app:!ChangeMe!@127.0.0.1:3306/ina_zaoui?serverVersion=8&charset=utf8mb4"

    # Pagination et upload
    MEDIA_PER_PAGE=25
    GUESTS_PER_PAGE=15
    MEDIA_MAX_SIZE=2M
    ```

4. **Créer la base de données et exécuter les migrations**

    ```bash
    php bin/console doctrine:database:create --if-not-exists
    php bin/console doctrine:migrations:migrate --no-interaction
    ```

5. **Charger les données de démonstration (Fixtures)**

    ```bash
    php bin/console doctrine:fixtures:load --no-interaction
    ```

    > Les fixtures créent 4 utilisateurs, 5 albums et 200 médias, et copient les images sources depuis `tests/Fixtures/images/` vers `public/uploads/test/`.

6. **Compilation des assets (en environnement de production uniquement)**

    En développement, AssetMapper sert les fichiers dynamiquement. Pour un environnement de production :

    ```bash
    php bin/console asset-map:compile
    ```

---

## 4. Usage

### Lancer le serveur local

Avec Symfony CLI :

```bash
symfony server:start
```

Ou avec le serveur PHP intégré :

```bash
php -S 127.0.0.1:8000 -t public
```

### URLs principales

| Espace              | URL                               | Accès                            |
| :------------------ | :-------------------------------- | :------------------------------- |
| Accueil             | `/`                               | Public                           |
| Portfolio           | `/portfolio` et `/portfolio/{id}` | Public                           |
| Liste des invités   | `/guests`                         | Public                           |
| Fiche d'un invité   | `/guest/{id}`                     | Public (invité actif uniquement) |
| À propos            | `/about`                          | Public                           |
| Connexion           | `/login`                          | Public                           |
| Gestion des médias  | `/admin/media`                    | `ROLE_USER` / `ROLE_ADMIN`       |
| Gestion des albums  | `/admin/album`                    | `ROLE_ADMIN`                     |
| Gestion des invités | `/admin/guest`                    | `ROLE_ADMIN`                     |

### Identifiants de test (Fixtures)

| Rôle         | Nom           | Email              | Mot de passe | Statut                          |
| :----------- | :------------ | :----------------- | :----------- | :------------------------------ |
| `ROLE_ADMIN` | Paul Martin   | `admin@test.com`   | `password`   | Actif                           |
| `ROLE_USER`  | Ursula Durand | `invite1@test.com` | `password`   | Actif                           |
| `ROLE_USER`  | Paula Cortani | `invite2@test.com` | `password`   | Actif                           |
| `ROLE_USER`  | Julien Frizot | `invite3@test.com` | `password`   | **Révoqué** (connexion bloquée) |

### Commande console personnalisée

Pour réinitialiser le mot de passe d'un utilisateur existant :

```bash
php bin/console app:user:set-password admin@test.com
```

---

## 5. Tests & Qualité de code

### Base de données de test & PHPUnit

En environnement `test`, Doctrine ajoute automatiquement le suffixe `_test` au nom de la base configurée (`config/packages/doctrine.yaml`). Vérifiez ou surchargez `DATABASE_URL` dans `.env.test.local` si nécessaire, puis initialisez la base de test :

```bash
php bin/console cache:clear --env=test
php bin/console doctrine:database:create --if-not-exists --env=test
php bin/console doctrine:migrations:migrate --no-interaction --env=test
php bin/console doctrine:fixtures:load --no-interaction --env=test
```

Exécuter la suite complète de tests (unitaires dans `tests/Unit/` et fonctionnels dans `tests/Functional/`) :

```bash
vendor/bin/phpunit
```

### Analyse statique (PHPStan)

La configuration `phpstan.dist.neon` cible le **niveau 6** sur `config/`, `public/`, `src/` et `tests/`, en s'appuyant sur le conteneur Symfony de développement :

```bash
php bin/console cache:warmup --env=dev
vendor/bin/phpstan analyse -c phpstan.dist.neon
```

### Formatage du code (PHP CS Fixer)

PHP CS Fixer est isolé dans `tools/php-cs-fixer/` avec les jeux de règles `@Symfony` et `@Symfony:risky` (`.php-cs-fixer.dist.php`) :

```bash
# Installation de l'outil (à faire une seule fois)
composer install --working-dir=tools/php-cs-fixer

# Vérification sans modification
php tools/php-cs-fixer/vendor/bin/php-cs-fixer fix --dry-run --diff --allow-risky=yes

# Application automatique des corrections
php tools/php-cs-fixer/vendor/bin/php-cs-fixer fix --allow-risky=yes
```

### Linters Symfony

```bash
php bin/console lint:twig templates/
php bin/console lint:yaml config/
php bin/console lint:container
```

---

## 6. Architecture & Choix d'implémentation

### Arborescence commentée de `src/`

```text
src/
├── Command/
│   └── SetUserPasswordCommand.php    # Commande CLI app:user:set-password
├── Controller/
│   ├── Admin/
│   │   ├── AlbumController.php       # CRUD albums (ROLE_ADMIN)
│   │   ├── GuestController.php       # CRUD invités, pagination & toggle-revoke (ROLE_ADMIN)
│   │   ├── MediaController.php       # Liste paginée, upload & suppression médias (ROLE_USER)
│   │   └── SecurityController.php    # Connexion (/login) et déconnexion (/logout)
│   └── HomeController.php            # Pages publiques (accueil, portfolio, invités, à propos)
├── DataFixtures/
│   └── AppFixtures.php               # Jeu de données de test + copie d'images
├── Dto/
│   └── GuestSummary.php              # DTO immuable pour l'agrégation invité + nombre de médias
├── Entity/
│   ├── Album.php                     # Entité Album
│   ├── Media.php                     # Entité Media (propriété non persistée $file pour l'upload)
│   └── User.php                      # Entité User (UserInterface, révocation, rôles)
├── EventListener/
│   ├── ExceptionListener.php         # Rendu des pages d'erreur front/admin hors mode debug
│   └── MediaRemoveListener.php       # Suppression physique du fichier avant suppression en BDD
├── Form/
│   ├── AlbumType.php                 # Formulaire Album
│   ├── GuestType.php                 # Formulaire Invité avec validation conditionnelle du mot de passe
│   └── MediaType.php                 # Formulaire Media avec validation d'image et champs admin
├── Repository/
│   ├── AlbumRepository.php
│   ├── MediaRepository.php           # Requêtes ciblées (findByAdmin, findByAlbum, findByUser)
│   └── UserRepository.php            # Requêtes invités, pagination et projection DTO GuestSummary
├── Security/
│   └── UserChecker.php               # Bloque la connexion des comptes révoqués
└── Kernel.php
```

### Modèle de données

L'application repose sur trois entités principales :

- **`User`** : Représente à la fois l'administrateur (`ROLE_ADMIN`) et les artistes invités (`ROLE_USER`). Possède un booléen `isRevoked` permettant de bloquer l'accès et de masquer l'invité sur le site public sans supprimer ses données.
- **`Album`** : Catégorie regroupant les médias du portfolio.
- **`Media`** : Œuvre rattachée à un `User` (suppression en cascade + `orphanRemoval: true` côté `User`) et optionnellement à un `Album` (`nullable`).

```mermaid
erDiagram
    USER ||--o{ MEDIA : "possède (cascade remove)"
    ALBUM ||--o{ MEDIA : "contient (optionnel)"

    USER {
        int id PK
        string name "nullable"
        text description "nullable"
        string email UK "length 180"
        json roles
        string password "nullable"
        bool isRevoked "default false"
    }

    ALBUM {
        int id PK
        string name
    }

    MEDIA {
        int id PK
        int user_id FK "nullable"
        int album_id FK "nullable"
        string path
        string title
    }
```

### Choix techniques notables

#### 1. Sécurité, Rôles et Révocation (`UserChecker` & CSRF)

- **Contrôle d'accès à deux niveaux** : `config/packages/security.yaml` définit la hiérarchie (`ROLE_ADMIN: ROLE_USER`) et les règles `access_control` (`/admin/album` pour `ROLE_ADMIN`, `/admin/media` pour `ROLE_USER`), complétées par les attributs `#[IsGranted]` sur les contrôleurs.
- **Isolation des données invité** : Dans `MediaController::index()`, un utilisateur sans `ROLE_ADMIN` est automatiquement restreint à ses propres médias (`$criteria['user'] = $currentUser`), et le paramètre `?userId=` est ignoré.
- **Révocation sans perte de données** : `App\Security\UserChecker` implémente `UserCheckerInterface` (`checkPreAuth` et `checkPostAuth`) et lève une `CustomUserMessageAccountStatusException` si `$user->isRevoked()` est vrai, empêchant toute connexion tout en conservant les médias en base tant que l'admin ne supprime pas le compte.
- **Sérialisation de session** : `User::__serialize()` remplace le hash du mot de passe par son empreinte `crc32c` afin de ne pas stocker le hash complet en session.
- **Protection CSRF** : Les actions sensibles (`admin_album_delete`, `admin_media_delete`, `admin_guest_delete`, `admin_guest_toggle_revoke`) vérifient explicitement un jeton CSRF dédié.

#### 2. Optimisation des requêtes Doctrine & DTO (`GuestSummary`)

Pour éviter de charger les collections complètes de `Media` lors de l'affichage de la liste des invités (`/guests`), `UserRepository::findGuestSummaries()` utilise une projection DQL directe vers le DTO `App\Dto\GuestSummary` :

```php
$qb = $this->createQueryBuilder('u')
    ->select(\sprintf('NEW %s(u.id, u.name, COUNT(m.id))', GuestSummary::class))
    ->leftJoin('u.medias', 'm')
    ->andWhere('u.roles IS NULL OR u.roles NOT LIKE :role')
    ->setParameter('role', '%"ROLE_ADMIN"%')
    ->groupBy('u.id', 'u.name');
```

De même, `MediaRepository::findByAdmin()` effectue un `innerJoin('m.user', 'u')` avec `select('m, u')` pour charger les médias et leur auteur en une seule requête.

#### 3. Suppression synchronisée des fichiers (`MediaRemoveListener`)

Plutôt que de dupliquer `unlink()` dans chaque contrôleur (notamment lors de la suppression d'un média seul ou de la suppression en cascade d'un invité et de ses 50+ médias), `App\EventListener\MediaRemoveListener` écoute l'événement Doctrine `Events::preRemove` sur l'entité `Media`. Il supprime le fichier correspondant dans `public/` via le composant `Filesystem` et journalise toute erreur sans bloquer la transaction.

#### 4. Gestion centralisée des exceptions (`ExceptionListener`)

Hors mode debug, `App\EventListener\ExceptionListener` intercepte `KernelEvents::EXCEPTION`. Si l'utilisateur navigue sur `/admin/*`, le listener restaure le token de sécurité depuis la session si nécessaire (`restoreSecurityTokenFromSession`) afin d'afficher le layout d'erreur adapté (`error/admin.html.twig` pour un utilisateur authentifié sur l'admin, `error/front.html.twig` sinon). Les erreurs 500 sont journalisées via `LoggerInterface`.

#### 5. Validation dynamique des formulaires

- `GuestType` utilise une closure `validation_groups` pour n'appliquer les contraintes de complexité du mot de passe (minimum 8 caractères, 1 majuscule, 1 chiffre) qu'à la création ou lorsqu'un nouveau mot de passe est saisi en édition.
- `MediaType` injecte les paramètres `%app.media.max_size%` et `%app.media.mime_types%` définis dans `config/services.yaml` et active `detectCorrupted: true` sur la contrainte `Image`.

#### 6. Stratégie Frontend (AssetMapper)

Le projet n'utilise ni Node.js ni Webpack : les dépendances frontend (`bootstrap` 5.3.3, `@popperjs/core` 2.11.8, CSS Bootstrap) sont gérées nativement via **Symfony AssetMapper** (`importmap.php` et `assets/app.js`), avec des polices locales (`dm-mono`) servies depuis `assets/fonts/`.

---

## 7. Intégration Continue (CI/CD)

Le dépôt inclut un pipeline GitHub Actions défini dans `.github/workflows/ci.yml`, déclenché automatiquement à chaque `push` et `pull_request` ciblant la branche `main`.

Le job `integration-tests` s'exécute sur `ubuntu-latest` avec **PHP 8.5** et un service **MySQL 8.0.44** :

1. Installation des dépendances Composer (`composer install`).
2. Préparation de la base de données de test (`cache:clear`, `doctrine:database:create`, `doctrine:migrations:migrate`, `doctrine:fixtures:load`).
3. Vérification du style de code avec **PHP CS Fixer** (`--dry-run --diff --allow-risky=yes`).
4. Warmup du cache `dev` et analyse statique **PHPStan** (`phpstan.dist.neon`).
5. Exécution complète des tests **PHPUnit** (`vendor/bin/phpunit`).
