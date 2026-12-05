# HEAL - HealthHub

[![Angular](https://img.shields.io/badge/Angular-18-red)](https://angular.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F)](https://spring.io/projects/spring-boot)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E)](https://nestjs.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)](https://docs.docker.com/compose/)

HEAL (HealthHub) est une plateforme hospitaliere de gestion des soins construite avec une architecture de microservices. Elle centralise les utilisateurs, les rendez-vous, les specialites medicales, les ordonnances, la facturation, les analyses biologiques et les notifications dans une interface Angular.

## Description GitHub

**Nom du depot :** `HEAL-HealthHub`

**Description courte :**

> Plateforme hospitaliere complete basee sur une architecture de microservices : Angular, Spring Boot, NestJS, Eureka, API Gateway, Keycloak, RabbitMQ, Docker et plusieurs bases de donnees.

**Topics suggeres :** `healthcare`, `hospital-management`, `microservices`, `angular`, `spring-boot`, `nestjs`, `rabbitmq`, `docker-compose`, `keycloak`, `healthtech`

## Fonctionnalites

- Authentification et gestion des utilisateurs
- Connexion Google et authentification a deux facteurs
- Gestion des profils, historiques de connexion et liens magiques
- Gestion des rendez-vous et des disponibilites
- Gestion des services, medecins, patients et departements
- Creation et consultation des ordonnances, avec generation PDF
- Gestion des factures et des paiements
- Suivi des analyses biologiques et diagnostiques
- Notifications internes et messagerie par departement
- Dashboard adapte aux roles administrateur, medecin et patient

## Architecture

| Composant | Technologie | Role |
|---|---|---|
| `frontend` | Angular 18 | Interface utilisateur web |
| `Api-Gateway` | Spring Cloud Gateway | Point d'entree des API |
| `Eureka` | Netflix Eureka | Decouverte des services |
| `config_server` | Spring Cloud Config | Configuration centralisee |
| `user_service` | Spring Boot / Java 17 | Utilisateurs, authentification et securite |
| `specialty-service` | Spring Boot / Java 17 | Specialites, departements, medecins et patients |
| `appointment-service` | Spring Boot / Java 17 | Rendez-vous et disponibilites |
| `ordonnance_service` | Spring Boot / Java 17 | Ordonnances et documents PDF |
| `lab-service` | Spring Boot / Java 17 | Analyses biologiques et diagnostics |
| `Factur` | Spring Boot / Java 17 | Facturation |
| `notification-` | NestJS / Node.js / PostgreSQL | Notifications et chat temps reel |
| `keycloak` | Keycloak | Gestion centralisee des identites |
| `rabbitmq` | RabbitMQ | Communication evenementielle |

## Stack technique

- Frontend : Angular 18, Bootstrap, RxJS, Socket.IO
- Backend : Spring Boot 4, Spring Cloud, Java 17
- Notifications : NestJS 11, Node.js, PostgreSQL
- Securite : Keycloak, OAuth2, Google OAuth, 2FA
- Bases de donnees : MySQL, PostgreSQL, H2
- Messagerie : RabbitMQ
- Conteneurisation : Docker et Docker Compose

## Structure du projet

```text
HEAL/
├── frontend/                # Application Angular
├── Api-Gateway/             # API Gateway Spring Cloud
├── Eureka/                  # Serveur Eureka
├── config_server/           # Serveur de configuration
├── user_service/            # Gestion des utilisateurs
├── specialty-service/       # Departements et medecins
├── appointment-service/     # Rendez-vous
├── ordonnance_service/      # Ordonnances PDF
├── lab-service/             # Analyses de laboratoire
├── Factur/                  # Factures
├── notification-/           # Notifications NestJS
├── keycloak-config/         # Configuration Keycloak
└── docker-compose.yml       # Orchestration des services
```

## Prerequis

- Docker Desktop
- Docker Compose
- Java 17
- Maven
- Node.js 20+ et npm
- Angular CLI 18

## Demarrage avec Docker

Depuis la racine du projet :

```bash
docker compose up --build
```

Pour reconstruire les images et afficher les logs :

```bash
docker compose up --build --watch
```

Pour arreter tous les services :

```bash
docker compose down
```

Pour conserver les volumes uniquement entre les reprises :

```bash
docker compose down
docker compose up --build
```

Pour supprimer egalement les donnees locales :

```bash
docker compose down -v
```

## URLs locales

| Service | URL |
|---|---|
| Application Angular | http://localhost:4200 |
| API Gateway | http://localhost:9000 |
| Eureka | http://localhost:8761 |
| Config Server | http://localhost:8888 |
| Specialty Service | http://localhost:8082 |
| Appointment Service | http://localhost:8083 |
| Ordonnance Service | http://localhost:8085 |
| Facturation | http://localhost:8001 |
| Notifications | http://localhost:3000 |
| Keycloak | http://localhost:8180 |
| RabbitMQ Management | http://localhost:15672 |

## Bases de donnees locales

| Base | Port hote | Identifiants Docker |
|---|---:|---|
| MySQL rendez-vous | `3306` | `root` / `root` |
| MySQL specialites | `3307` | `root` / `root` |
| MySQL ordonnances | `3308` | `root` / `root` |
| PostgreSQL notifications | `5432` | `postgres` / `postgres` |

Les identifiants RabbitMQ par defaut sont `guest` / `guest`.

## Demarrage manuel

### Frontend

```bash
cd frontend
npm install
npm start
```

L'application sera disponible sur http://localhost:4200.

### Service NestJS de notifications

```bash
cd notification-
npm install
npm run start:dev
```

### Services Spring Boot

Chaque dossier Spring Boot peut etre lance avec son wrapper Maven :

```bash
cd user_service
./mvnw spring-boot:run
```

Sur Windows PowerShell, utilisez `mvnw.cmd` :

```powershell
cd user_service
.\mvnw.cmd spring-boot:run
```

Avant un demarrage manuel, assurez-vous que Eureka, le Config Server, MySQL, PostgreSQL, RabbitMQ et Keycloak sont disponibles selon les besoins du service.

## Configuration

- Les variables Docker sont definies dans `docker-compose.yml`.
- Les configurations Spring se trouvent dans `src/main/resources/application.properties` et dans `config_server/src/main/resources/config/`.
- Les configurations du frontend se trouvent dans `frontend/src/environments/`.
- Les identifiants fournis dans le projet sont adaptes au developpement local. Ils doivent etre remplaces par des secrets securises en production.

## Tests

### Angular

```bash
cd frontend
npm test
npm run build
```

### NestJS

```bash
cd notification-
npm test
npm run test:e2e
```

### Spring Boot

```bash
cd <service-directory>
./mvnw test
```

## Etat d'implementation

Le projet comprend plusieurs services fonctionnels et des composants Dockerises. Certains services peuvent necessiter une configuration locale supplementaire selon les variables d'environnement, les bases de donnees ou l'infrastructure de securite disponible.

## Contribution

1. Creer une branche depuis `main`.
2. Developper une fonctionnalite ou corriger un probleme.
3. Ajouter ou mettre a jour les tests.
4. Verifier le build du composant concerne.
5. Ouvrir une Pull Request avec une description claire.
