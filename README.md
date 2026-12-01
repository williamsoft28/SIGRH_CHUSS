# SIGRH_CHUSS
# SIGRH-CHUSS
### Système intégré de gestion de la restauration hospitalière du Centre Hospitalier Universitaire Sourô Sanou

## Présentation

**SIGRH-CHUSS** est une application web développée pour faciliter la gestion et le suivi des activités liées à la restauration hospitalière du Centre Hospitalier Universitaire Sourô Sanou (CHUSS).

Le système vise à améliorer l'organisation des services, le suivi des bénéficiaires et la gestion des bons de repas, tout en facilitant le contrôle et la production de rapports.

## Fonctionnalités principales

- **Gestion des bénéficiaires :** enregistrement, consultation et mise à jour des informations.
- **Gestion des menus :** création et suivi des menus de restauration.
- **Bons de repas :** génération et consultation des bons avec QR Code.
- **Contrôle des repas :** vérification des bons lors de la distribution.
- **Gestion des déclarations :** enregistrement et validation des déclarations.
- **Gestion des alertes :** suivi des alertes et avertissements.
- **Gestion des dérogations :** traitement des demandes particulières.
- **Rapports :** génération de rapports pour le suivi des activités.
- **Gestion des utilisateurs :** accès selon les rôles et permissions.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| PHP 8.3+ | Langage backend |
| Laravel 13 | Framework backend |
| MySQL / SQLite | Gestion de base de données |
| JavaScript | Interactions frontend |
| Alpine.js | Interactivité |
| Tailwind CSS | Interface utilisateur |
| Vite | Compilation des ressources |
| Composer | Gestion des dépendances PHP |
| NPM | Gestion des dépendances JavaScript |

## Installation

### Prérequis

- PHP 8.3 ou supérieur
- Composer
- Node.js et NPM
- Git
- MySQL ou SQLite

### 1. Cloner le projet

```bash
git clone https://github.com/williamsoft28/SIGRH_CHUSS.git
cd SIGRH_CHUSS/sigrh-chuss
```

### 2. Installer les dépendances

```bash
composer install
npm install
```

### 3. Configurer l'environnement

```bash
cp .env.example .env
php artisan key:generate
```

Configure ensuite les paramètres de connexion à ta base de données dans le fichier `.env`.

### 4. Exécuter les migrations

```bash
php artisan migrate
```

### 5. Compiler les ressources frontend

```bash
npm run build
```

### 6. Démarrer l'application

```bash
php artisan serve
```

L'application sera accessible à l'adresse :

`http://127.0.0.1:8000`

## Structure du projet

Le projet suit l'architecture MVC de Laravel :

- `app/` : contrôleurs, modèles et logique applicative.
- `routes/` : définition des routes.
- `resources/` : vues et ressources frontend.
- `database/` : migrations, seeders et factories.
- `public/` : fichiers publics de l'application.
- `tests/` : tests de l'application.

## Objectif du projet

Contribuer à la digitalisation de la gestion de la restauration hospitalière à travers une solution centralisée, organisée et adaptée aux besoins des différents services.

## Auteur

**Wilfried ZOUBGA**  
Analyste programmeur

GitHub : [@williamsoft28](https://github.com/williamsoft28)

---

*Projet réalisé dans le cadre de la digitalisation des processus de gestion de la restauration hospitalière au CHUSS.*
