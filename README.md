# TP4 – Application Full Stack : API REST Spring Boot + Frontend Angular

**Réalisé par :** Habbouba Maria

## 📋 Description

Ce TP met en œuvre une application **full stack** de gestion de produits, séparée en deux parties indépendantes :
- Un **backend** exposant une **API REST** développée avec Spring Boot
- Un **frontend** développé avec **Angular** consommant cette API pour afficher et gérer les produits

## 🛠️ Technologies utilisées

**Backend**
- Java / Spring Boot
- Spring Data JPA
- Base de données H2

**Frontend**
- Angular
- TypeScript

## 📁 Structure du projet

```
backend/
└── src/main/java/com/youssfi/productapp/
    ├── controller/          → ProductRestController (endpoints REST)
    ├── model/                → Product (entité JPA)
    └── repository/            → ProductRepository
    └── resources/
        ├── application.properties
        └── data.sql            → Jeu de données initial

frontend/
└── src/app/
    ├── models/               → product.model.ts
    ├── services/              → product.service.ts (appels HTTP vers l'API)
    ├── pages/
    │   ├── home/                → Page d'accueil
    │   └── products/             → Affichage et gestion des produits
    ├── app.component.ts / .html
    ├── app.routes.ts           → Routing Angular
    └── app.config.ts
```

## ⚙️ Concepts clés

- Création d'une **API REST** avec Spring Boot (`@RestController`, `@RequestMapping`)
- Communication **frontend ↔ backend** via HTTP (Angular `HttpClient`)
- Architecture Angular basée sur les **composants**, **services** et le **routing**
- Séparation claire entre la couche présentation (Angular) et la couche métier/données (Spring Boot)
- Chargement de données initiales via `data.sql`

## ▶️ Exécution

**Backend**
```bash
cd backend
mvn spring-boot:run
```
API disponible sur `http://localhost:8080`

**Frontend**
```bash
cd frontend
npm install
ng serve
```
Application disponible sur `http://localhost:4200`

