# Étude de Cas : Analyse Scalabilité/Performance des APIs Modernes

Plateforme de réservation d'hôtels exposant les mêmes fonctionnalités métier via 4 protocoles différents pour comparer leurs performances : REST, SOAP, GraphQL et gRPC.

## Technologies

- **Java 17**
- **Spring Boot 3.2.0**
- **MySQL 8.0**
- **gRPC**
- **GraphQL**
- **Apache CXF (SOAP)**
- **Docker & Docker Compose**

## Prérequis

- Java 17+
- Maven 3.6+
- Docker & Docker Compose

## Installation

### 1. Démarrer la Base de Données

```bash
docker-compose up -d
```

### 2. Compiler le Projet

```bash
mvn clean install
```

### 3. Lancer l'Application

```bash
mvn spring-boot:run
```

L'application démarrera sur :
- **Port 8080** (Web/REST/SOAP/GraphQL)
- **Port 9090** (gRPC)

## Accès aux APIs

### REST API

- URL base : `http://localhost:8080/api/rest`
- Exemples :
  - `GET /reservations` - Liste toutes les réservations
  - `POST /reservations?clientId=1&chambreId=1` - Créer une réservation
  - `GET /reservations/{id}` - Récupérer une réservation
  - `PUT /reservations/{id}` - Mettre à jour une réservation
  - `DELETE /reservations/{id}` - Supprimer une réservation

### SOAP Web Service

- WSDL : `http://localhost:8080/services/reservations?wsdl`
- Endpoint : `http://localhost:8080/services/reservations`

### GraphQL

- Interface GraphiQL : `http://localhost:8080/graphiql`
- Endpoint : `http://localhost:8080/graphql`

Exemple de Query :
```graphql
query {
  getAllReservations {
    id
    dateDebut
    dateFin
    client {
      nom
      prenom
      email
    }
    chambre {
      type
      prix
    }
  }
}
```

Exemple de Mutation :
```graphql
mutation {
  createReservation(
    clientId: 1
    chambreId: 1
    dateDebut: "2024-01-01"
    dateFin: "2024-01-05"
    preferences: "Vue mer"
  ) {
    id
    dateDebut
    dateFin
  }
}
```

### gRPC Service

- Serveur : `localhost:9090`
- Outil recommandé : **BloomRPC**, **Postman** (avec support gRPC), ou **grpcurl**

Fichier proto : `src/main/proto/hotel.proto`

## Tests de Performance

Utilisez les outils suivants pour tester et comparer les performances :

- **JMeter** - Scénarios complexes HTTP/SOAP
- **k6** - Tests de charge scriptés
- **Gatling** - Tests haute performance
- **ghz** - Tests gRPC spécifiques

## Structure du Projet

```
src/main/java/com/hotel/
├── performance/
│   ├── controller/
│   ├── graphql/
│   ├── grpc/
│   ├── model/
│   ├── repository/
│   ├── service/
│   └── soap/
```

## Base de Données

Configuration MySQL (docker-compose.yml) :
- Port : **3307**
- Database : **hotel_db** 
- User : **root**
- Password : **rootpassword**

## Auteur

**MECHACH MAROUANE**
