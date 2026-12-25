# SaveLife : gestion d’une banque de sang

Application web de gestion du don de sang en Tunisie : inscription des donneurs, prise de rendez-vous, suivi des dons et des stocks, demandes des hôpitaux, et un assistant conversationnel qui répond aux questions sur le don.

## Fonctionnalités

### Visiteur
- Pages d’accueil, à propos, contact et information sur le don (`/`, `/about`, `/contact`, `/don`)
- Liste des centres de collecte (`/centers`)
- Inscription comme donneur (`/donor/inscription`)

### Donneur
- Connexion et tableau de bord personnel
- Prise de rendez-vous dans un centre de collecte
- Page de confirmation, avec possibilité d’annuler le rendez-vous

### Agent de banque de sang
- Consultation des rendez-vous, des dons, des stocks et des donneurs
- Confirmation ou annulation des rendez-vous
- Validation des dons
- Ajustement des quantités en stock

### Administrateur
- Vue d’ensemble : donneurs, dons, stocks, rendez-vous et comptes
- Activation ou désactivation d’un donneur
- Ajout, modification, ajustement et suppression des stocks

### Médecin hospitalier
- Page de connexion et tableau de bord dédiés
- L’API gère les demandes de sang, mais le tableau de bord n’y est pas encore relié

### Assistant conversationnel
- Questions en français sur le don de sang, dans le contexte tunisien
- Réponses courtes générées localement par Llama 3 via Ollama
- Message de repli si le service est indisponible

## Règles de gestion

- Un nouveau don est créé avec le statut `EN_ATTENTE`, puis peut être `VALIDE` ou `REJETE` avec un motif.
- Un rendez-vous peut être confirmé ou annulé.
- Un stock ne peut pas devenir négatif lors d’un ajustement ; son seuil minimum par défaut est de 10.
- Deux hôpitaux ne peuvent pas être créés avec le même nom.
- La validation d’un don ne met pas automatiquement le stock à jour.

## Modèle de données

| Domaine | Entités |
|---|---|
| Utilisateurs | `Utilisateur`, puis `Donneur`, `AgentBanque`, `MedecinHopital`, `Administrateur` (héritage JPA `JOINED`) |
| Don | `Don`, `TestSanguin`, `PocheSang`, `Certificat` |
| Organisation | `CentreDon`, `Hopital`, `Stock`, `RendezVous`, `DemandeSang` |
| Prévues pour la suite | `Notification`, `Rapport`, `Role`, `Permission`, `Chatbot`, `Admin` |

| Énumération | Valeurs |
|---|---|
| Groupe sanguin | A+, A-, B+, B-, AB+, AB-, O+, O- |
| Priorité d’une demande | Normale, urgente, critique |
| Statut d’un don | En attente, validé, rejeté, effectué |
| Statut d’un rendez-vous | En attente, confirmé, annulé, effectué, manqué |
| Statut d’une poche | Disponible, réservée, utilisée, expirée |
| Badge donneur | Bronze, argent, or, platine |

## Technologies

| Couche | Technologie | Usage |
|---|---|---|
| Backend | Java 21 | Langage |
| | Spring Boot 3.3.5 | API REST (Spring Web) |
| | Spring Data JPA / Hibernate | Accès aux données |
| | Spring Validation | Dépendance de validation |
| | Lombok | Réduction du code répétitif |
| | Maven | Build et dépendances |
| Base de données | PostgreSQL | Stockage |
| Frontend | React 19 et TypeScript | Interface |
| | Vite 8 | Serveur de développement et build |
| | React Router 7 | Routage et routes par rôle |
| | Axios | Appels HTTP |
| | CSS Modules | Styles par composant |
| | Radix UI, Lucide | Composants et icônes (dépendances) |
| IA | Ollama, `llama3` | Chatbot local (température 0,3) |
| Conception | StarUML | Diagrammes UML |

## Architecture

```
React (port 5173)  ──HTTP/JSON──>  Spring Boot (port 8080)  ──JPA──>  PostgreSQL
                                          │
                                          └──HTTP──>  Ollama (port 11434)
```

Le backend suit une organisation en couches : contrôleurs, services, dépôts JPA et entités.

## Structure

```
.
├── banque-sang-backend/     API REST Spring Boot
│   └── src/main/java/com/banquesang/
│       ├── config/          Configuration (CORS)
│       ├── controller/      Points d’entrée de l’API
│       ├── service/         Logique métier et appel à Ollama
│       ├── repository/      Accès aux données (JPA)
│       └── model/           Entités, DTO et énumérations
├── banque-sang-frontend/    Interface React
│   └── src/
│       ├── api/             Appels à l’API
│       ├── pages/           Pages par profil
│       ├── routes/          Routage et protection par rôle
│       └── context/         Authentification
└── *.mdj                    Diagrammes UML (StarUML)
```

## Installation

### Prérequis

- JDK 21 et Maven
- Node.js 20.19+ ou 22.12+
- PostgreSQL
- [Ollama](https://ollama.com) (nécessaire uniquement pour le chatbot)

### 1. Base de données

```sql
CREATE USER pfa_user WITH PASSWORD 'votre_mot_de_passe';
CREATE DATABASE banque_sang OWNER pfa_user;
```

Reportez ce mot de passe dans `banque-sang-backend/src/main/resources/application.properties`. Les tables sont créées ou mises à jour automatiquement au démarrage (`ddl-auto=update`).

### 2. Chatbot

```bash
ollama pull llama3
```

Ollama doit écouter sur `http://localhost:11434`.

### 3. Backend

```bash
cd banque-sang-backend
mvn spring-boot:run
```

L’API est disponible sur `http://localhost:8080/api`.

### 4. Frontend

```bash
cd banque-sang-frontend
npm install
npm run dev
```

L’application est disponible sur `http://localhost:5173`.

### 5. Créer un premier administrateur

```bash
curl -X POST http://localhost:8080/api/admins \
  -H "Content-Type: application/json" \
  -d '{"nom":"Admin","prenom":"Test","email":"admin@example.com","motDePasse":"admin123","niveauAcces":1}'
```

## Aperçu de l’API

| Ressource | Route |
|---|---|
| Connexion | `POST /api/auth/login` |
| Donneurs | `/api/donneurs` |
| Rendez-vous | `/api/rendez-vous` (`/{id}/confirmer`, `/{id}/annuler`) |
| Dons | `/api/dons` (`/{id}/valider`, `/{id}/exclure`) |
| Stocks | `/api/stocks` (`/groupe/{groupeSanguin}`, `/{id}/ajuster`) |
| Demandes de sang | `/api/demandes` |
| Centres de don | `/api/centres-don` |
| Hôpitaux | `/api/hopitaux` |
| Médecins, agents, administrateurs | `/api/medecins`, `/api/agents`, `/api/admins` |
| Chatbot | `POST /api/chat` |

## Limites et pistes d’amélioration

Ce projet est un prototype académique. Il ne doit pas être utilisé avec des données réelles en l’état.

- Les mots de passe sont stockés en clair.
- Le jeton de connexion est une simple chaîne prévisible et l’API ne le vérifie pas : la protection par rôle n’existe que côté frontend.
- Certaines fonctions ne sont pas encore implémentées : certificats de don, rappels de rendez-vous, notifications, rapports.
- Prochaines étapes : Spring Security, hachage BCrypt, jetons JWT, tests automatisés.

## Auteure

Aya Moussa, projet de fin d’année (PFA).
