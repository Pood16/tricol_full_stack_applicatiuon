# Tricol Supply Chain Management System

A full-stack web application for managing the supply chain of **Tricol**, a company specializing in the design and manufacturing of professional clothing. The system covers supplier management, product inventory, supplier orders, FIFO-based stock management, issue slips for production workshops, and role-based user administration.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [API Reference](#api-reference)
- [Roles & Permissions](#roles--permissions)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [Configuration](#configuration)

---

## Features

| Module | Description |
|---|---|
| **Authentication** | Session-based login/register, JWT-ready interceptors, auto-redirect on 401 |
| **Supplier Management** | Full CRUD for suppliers with pagination and search |
| **Product Management** | Full CRUD for products with stock level monitoring and configurable minimum thresholds |
| **Supplier Order Management** | Create, validate, receive, and cancel supplier orders with automatic stock entry on reception |
| **Stock Management (FIFO)** | Lot-based FIFO inventory valuation, movement history, and low-stock alerts |
| **Issue Slips (Bons de Sortie)** | Draft → Validate workflow for workshop material withdrawals with automatic FIFO stock deduction |
| **Dashboard & Statistics** | Charts for orders, stock, movements, issue slips, suppliers, and users (Apache ECharts) |
| **User Administration** | Admin panel for managing users, assigning roles, and granting fine-grained permissions |
| **Permission Guards** | Route-level and component-level permission checks |

---

## Tech Stack

### Frontend
## Repository: https://github.com/Pood16/tricol-front

| Technology | Version | Purpose |
|---|---|---|
| [Angular](https://angular.dev) | 20.x | SPA framework |
| TypeScript | ~5.9 | Language |
| [Tailwind CSS](https://tailwindcss.com) | 4.x | Utility-first styling |
| [DaisyUI](https://daisyui.com) | 5.x | Tailwind component library |
| [Apache ECharts](https://echarts.apache.org) | 6.x | Charts and data visualization |
| [ngx-toastr](https://github.com/scttcper/ngx-toastr) | 19.x | Toast notifications |
| RxJS | ~7.8 | Reactive programming |

### Backend
## Repository: https://github.com/Pood16/tricol-backend

| Technology | Version | Purpose |
|---|---|---|
| [Spring Boot](https://spring.io/projects/spring-boot) | 3.5.7 | REST API framework |
| Java | 17 | Language |
| [Spring Data JPA](https://spring.io/projects/spring-data-jpa) | (managed) | Database access layer |
| [Liquibase](https://www.liquibase.org) | 4.31 | Database schema migrations |
| [MySQL](https://www.mysql.com) | 8.x | Relational database |
| [Lombok](https://projectlombok.org) | (managed) | Boilerplate reduction |
| [MapStruct](https://mapstruct.org) | 1.6.3 | Entity ↔ DTO mapping |
| Spring Validation | (managed) | Request body validation |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Browser (Angular SPA)                       │
│                                                                     │
│  Landing ─ Auth ─ Suppliers ─ Products ─ Orders ─ Admin ─ Profile  │
│                         ↕ HTTP (REST)                               │
└─────────────────────────────────────────────────────────────────────┘
                           ↕ :8081/api/v1
┌─────────────────────────────────────────────────────────────────────┐
│                    Spring Boot Backend                              │
│                                                                     │
│  Controller → Service → Repository → JPA Entity                    │
│                         ↕                                          │
│              MySQL 8  (Liquibase migrations)                        │
└─────────────────────────────────────────────────────────────────────┘
```

The frontend communicates exclusively with the backend REST API. Authentication state is maintained via HTTP-only session cookies managed by Spring Security; Angular's `AuthInterceptor` handles 401 responses and forwards credentials automatically.

---

## Project Structure

### Repository Layout

```
tricol_full_stack_application/
├── tricol-front/          # Angular frontend (git submodule)
└── tricol-backend/        # Spring Boot backend (git submodule)
```

### Frontend (`tricol-front/src/app/`)

```
src/app/
├── app.routes.ts           # Top-level route definitions
├── app.config.ts           # Application providers (router, HTTP, toastr)
├── core/
│   ├── auth/               # Authorization service, permission constants & utilities
│   ├── config/             # App-wide configuration
│   ├── guards/             # authGuard, permissionGuard
│   ├── interceptors/       # authInterceptor (credentials, 401 handling)
│   ├── models/             # TypeScript interfaces (Supplier, Product, Order, …)
│   └── services/           # API services (auth, supplier, product, order, stock, user, statistics)
├── features/
│   ├── auth/               # Login & registration components
│   ├── landing/            # Public landing page
│   ├── suppliers/          # Supplier management
│   ├── products/           # Product management
│   ├── orders/             # Order management
│   ├── profile/            # User profile
│   └── admin/              # Admin panel (user management)
└── shared/
    ├── layouts/            # AppLayoutComponent (sidebar + topbar shell)
    ├── forbidden/          # 403 page
    └── not-found/          # 404 page
```

### Backend (`tricol-backend/src/main/java/org/tricol/supplierchain/`)

```
org.tricol.supplierchain/
├── Brief6TricolSupplierChainApplication.java   # Entry point
├── config/                 # JacksonConfig (serialization settings)
├── controller/             # REST controllers
│   ├── FournisseurController.java
│   ├── ProduitController.java
│   ├── CommandeFournisseurController.java
│   ├── StockController.java
│   ├── BonSortieController.java
│   └── GlobalHandler.java  # @ControllerAdvice error handler
├── service/                # Business logic (FIFO algorithm, order lifecycle, …)
├── repository/             # Spring Data JPA repositories
├── entity/                 # JPA entities
├── dto/                    # Request / Response DTOs
├── mapper/                 # MapStruct mappers
├── enums/                  # Enumerations (statuses, movement types, …)
└── exception/              # Custom exception classes
```

---

## Data Models

### Entities

#### Fournisseur (Supplier)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `raisonSociale` | String | Company name |
| `adresse` | String | Street address |
| `ville` | String | City |
| `personneContact` | String | Contact person name |
| `email` | String | Email address |
| `telephone` | String | Phone number |
| `ice` | String | Tax identification number |

#### Produit (Product)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `referenceProduit` | String | Product reference code |
| `nom` | String | Product name |
| `description` | String | Description |
| `prixUnitaire` | BigDecimal | Unit price |
| `categorie` | String | Category |
| `stockActuel` | Integer | Current stock quantity |
| `pointCommande` | Integer | Reorder point (minimum threshold) |
| `uniteMesure` | String | Unit of measure |

#### CommandeFournisseur (Supplier Order)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `numeroCommande` | String | Order number (auto-generated) |
| `fournisseur` | Fournisseur | Associated supplier |
| `dateCommande` | LocalDate | Order date |
| `dateLivraisonPrevue` | LocalDate | Expected delivery date |
| `dateLivraisonEffective` | LocalDate | Actual delivery date |
| `statut` | StatutCommande | `EN_ATTENTE` \| `VALIDEE` \| `LIVREE` \| `ANNULEE` |
| `montantTotal` | BigDecimal | Auto-calculated total amount |
| `lignesCommande` | List\<LigneCommande\> | Order lines |

#### LotStock (Stock Lot — FIFO)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `numeroLot` | String | Unique lot number |
| `produit` | Produit | Associated product |
| `dateEntree` | LocalDateTime | Entry date (used for FIFO ordering) |
| `quantiteInitiale` | Integer | Initial quantity received |
| `quantiteRestante` | Integer | Remaining quantity |
| `prixAchat` | BigDecimal | Purchase unit price |
| `commande` | CommandeFournisseur | Source order |
| `statut` | StatutLot | `DISPONIBLE` \| `EPUISE` |

#### MouvementStock (Stock Movement)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `produit` | Produit | Associated product |
| `type` | TypeMouvement | `ENTREE` \| `SORTIE` |
| `quantite` | Integer | Quantity moved |
| `dateMouvement` | LocalDateTime | Movement timestamp |

#### BonSortie (Issue Slip)
| Field | Type | Description |
|---|---|---|
| `id` | Long | Primary key |
| `numeroBon` | String | Unique document number |
| `dateSortie` | LocalDate | Issue date |
| `atelier` | Atelier | `COUPE` \| `COUTURE` \| `FINITION` \| `QUALITE` \| `MAINTENANCE` |
| `motif` | MotifBonSortie | `PRODUCTION` \| `MAINTENANCE` \| `AUTRE` |
| `statut` | StatutBonSortie | `BROUILLON` \| `VALIDE` \| `ANNULE` |
| `lignesBonSortie` | List\<LigneBonSortie\> | Issue lines |

---

## API Reference

Base URL: `http://localhost:8081/api/v1`

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Login and start session |
| `POST` | `/auth/logout` | Logout and end session |
| `GET` | `/auth/me` | Get current authenticated user |

### Suppliers

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/fournisseurs` | List all suppliers (paginated) |
| `GET` | `/fournisseurs/{id}` | Get a supplier by ID |
| `POST` | `/fournisseurs` | Create a new supplier |
| `PUT` | `/fournisseurs/{id}` | Update a supplier |
| `DELETE` | `/fournisseurs/{id}` | Delete a supplier |

### Products

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/produits` | List all products (paginated) |
| `GET` | `/produits/{id}` | Get a product by ID |
| `POST` | `/produits` | Create a new product |
| `PUT` | `/produits/{id}` | Update a product |
| `DELETE` | `/produits/{id}` | Delete a product |
| `GET` | `/produits/{id}/stock` | Get stock information for a product |

### Supplier Orders

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/commandes` | List all orders (paginated, sortable) |
| `GET` | `/commandes/{id}` | Get an order by ID |
| `POST` | `/commandes` | Create a new order |
| `PUT` | `/commandes/{id}` | Update an order |
| `DELETE` | `/commandes/{id}` | Delete an order |
| `GET` | `/commandes/fournisseur/{id}` | List orders for a specific supplier |
| `PUT` | `/commandes/{id}/valider` | Validate an order |
| `PUT` | `/commandes/{id}/reception` | Mark an order as received (triggers FIFO stock entry) |
| `PUT` | `/commandes/{id}/annuler` | Cancel an order |

### Stock Management

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/stock` | Global stock overview |
| `GET` | `/stock/produit/{id}` | Stock detail by product (with FIFO lots) |
| `GET` | `/stock/mouvements` | Full movement history |
| `GET` | `/stock/mouvements/produit/{id}` | Movement history for a specific product |
| `GET` | `/stock/alertes` | Products below reorder point |
| `GET` | `/stock/valorisation` | Total stock valuation using FIFO pricing |

### Issue Slips (Bons de Sortie)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/bons-sortie` | List all issue slips (paginated) |
| `GET` | `/bons-sortie/{id}` | Get an issue slip by ID |
| `POST` | `/bons-sortie` | Create a draft issue slip |
| `PUT` | `/bons-sortie/{id}` | Update a draft issue slip |
| `PUT` | `/bons-sortie/{id}/valider` | Validate an issue slip (triggers FIFO stock deduction) |
| `PUT` | `/bons-sortie/{id}/annuler` | Cancel an issue slip |
| `GET` | `/bons-sortie/atelier/{atelier}` | List issue slips for a specific workshop |

### Administration

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/admin/users` | List all users (paginated) |
| `PUT` | `/admin/users/{id}/role` | Assign a role to a user |
| `GET` | `/admin/users/{id}/permissions` | Get a user's permissions |
| `PUT` | `/admin/users/{id}/permissions` | Grant or revoke a specific permission |

### Statistics

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/statistics` | Aggregated dashboard statistics (stock, orders, movements, issue slips, suppliers, users) |

---

## Roles & Permissions

### Roles

| Role | Description |
|---|---|
| `ADMIN` | Full system access, user and role management |
| `RESPONSABLE_ACHATS` | Manages suppliers and supplier orders |
| `MAGASINIER` | Manages stock, receives orders, creates issue slips |
| `CHEF_ATELIER` | Validates issue slips for workshop consumption |

### Permissions

| Permission | Resource | Action | Description |
|---|---|---|---|
| `FOURNISSEUR_CREATE` | FOURNISSEUR | WRITE | Create / update / delete suppliers |
| `FOURNISSEUR_READ` | FOURNISSEUR | READ | View suppliers |
| `PRODUIT_CREATE` | PRODUIT | WRITE | Create / update / delete products |
| `PRODUIT_READ` | PRODUIT | READ | View products |
| `PRODUIT_CONFIGURE_ALERT` | PRODUIT | CONFIGURE | Set minimum stock thresholds |
| `COMMANDE_CREATE` | COMMANDE | WRITE | Create and update orders |
| `COMMANDE_VALIDATE` | COMMANDE | VALIDATE | Validate orders |
| `COMMANDE_CANCEL` | COMMANDE | CANCEL | Cancel orders |
| `COMMANDE_RECEIVE` | COMMANDE | RECEIVE | Receive orders (stock entry) |
| `COMMANDE_READ` | COMMANDE | READ | View orders |
| `STOCK_READ` | STOCK | READ | View stock and lots |
| `STOCK_VALUATION_READ` | STOCK | VALUATION | View FIFO stock valuation |
| `STOCK_HISTORY_READ` | STOCK | HISTORY | View movement history |
| `BON_SORTIE_CREATE` | BON_SORTIE | WRITE | Create draft issue slips |
| `BON_SORTIE_VALIDATE` | BON_SORTIE | VALIDATE | Validate issue slips |
| `BON_SORTIE_CANCEL` | BON_SORTIE | CANCEL | Cancel issue slips |
| `BON_SORTIE_READ` | BON_SORTIE | READ | View issue slips |
| `USER_MANAGE` | USER | MANAGE | Manage users and roles |
| `AUDIT_VIEW` | AUDIT | VIEW | View audit logs |

---

## Prerequisites

| Tool | Minimum Version |
|---|---|
| Java JDK | 17 |
| Apache Maven | 3.8 |
| MySQL Server | 8.0 |
| Node.js | 18 |
| npm | 9 |
| Angular CLI | 20 |

---

## Getting Started

### 1. Clone the repository with submodules

```bash
git clone --recurse-submodules https://github.com/Pood16/tricol_full_stack_applicatiuon.git
cd tricol_full_stack_applicatiuon
```

If already cloned without submodules:

```bash
git submodule update --init --recursive
```

---

### Backend Setup

#### 2. Configure the database

Create the MySQL database (or let the application create it automatically):

```sql
CREATE DATABASE IF NOT EXISTS team_tricol_supplier_chain;
```

#### 3. Configure `application.properties`

Edit `tricol-backend/src/main/resources/application.properties`:

```properties
# Database
spring.datasource.url=jdbc:mysql://localhost:3306/team_tricol_supplier_chain?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USER
spring.datasource.password=YOUR_MYSQL_PASSWORD

# Server port
server.port=8081
```

#### 4. Build and run the backend

```bash
cd tricol-backend
./mvnw spring-boot:run
```

Liquibase will automatically apply all database migrations on startup. The API will be available at `http://localhost:8081`.

---

### Frontend Setup

#### 5. Install dependencies

```bash
cd tricol-front
npm install
```

#### 6. Configure the API base URL (optional)

The API base URL is defined in `src/app/core/services/api.service.ts`:

```typescript
private readonly baseUrl = "http://localhost:8081/api/v1";
```

Update this value if your backend runs on a different host or port.

#### 7. Start the development server

```bash
npm start
# or
ng serve
```

The application will be available at `http://localhost:4200`.

---

## Running the Application

### Development (both services)

Start the backend first, then the frontend:

```bash
# Terminal 1 — Backend
cd tricol-backend && ./mvnw spring-boot:run

# Terminal 2 — Frontend
cd tricol-front && npm start
```

Open your browser at **http://localhost:4200**.

### Production Build

**Backend:**
```bash
cd tricol-backend
./mvnw clean package -DskipTests
java -jar target/supplierchain-0.0.1-SNAPSHOT.jar
```

**Frontend:**
```bash
cd tricol-front
npm run build
# Output: dist/tricol-front/
```

### Running Tests

**Frontend unit tests (Karma/Jasmine):**
```bash
cd tricol-front
npm test
```

**Backend tests (JUnit/Spring Boot Test):**
```bash
cd tricol-backend
./mvnw test
```

---

## Configuration

### Backend (`application.properties`)

| Property | Default | Description |
|---|---|---|
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/team_tricol_supplier_chain` | JDBC connection URL |
| `spring.datasource.username` | `root` | Database username |
| `spring.datasource.password` | *(empty)* | Database password |
| `spring.datasource.driver-class-name` | `com.mysql.cj.jdbc.Driver` | JDBC driver |
| `spring.jpa.hibernate.ddl-auto` | `validate` | Schema validation mode (Liquibase manages DDL) |
| `spring.jpa.show-sql` | `true` | Log SQL statements |
| `spring.liquibase.change-log` | `classpath:db/changelog/master.xml` | Liquibase changelog path |
| `server.port` | `8081` | HTTP port |

### Frontend

| Setting | Location | Default |
|---|---|---|
| API base URL | `src/app/core/services/api.service.ts` | `http://localhost:8081/api/v1` |
| Toast timeout | `src/app/app.config.ts` | `3000 ms` |
| Toast position | `src/app/app.config.ts` | `toast-top-right` |
