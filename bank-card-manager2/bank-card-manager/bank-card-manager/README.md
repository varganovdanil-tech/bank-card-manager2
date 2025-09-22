# Bank Card Manager

Spring Boot application for managing bank cards.

## Features
- Create and manage bank cards
- View card information  
- Transfer between cards
- Transaction history

## Technologies
- Java 11
- Spring Boot 2.7.0
- H2 Database
- Maven

## API Endpoints
- GET /api/cards - Get all cards
- POST /api/cards - Create new card
- GET /api/cards/{id} - Get card by ID
- PUT /api/cards/{id}/block - Block card
- POST /api/transfers - Transfer between cards

## Run Application
```bash
mvn spring-boot:run
```

## H2 Console
http://localhost:8080/h2-console
