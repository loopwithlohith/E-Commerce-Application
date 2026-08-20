# E-commerce-Application

A RESTful E-Commerce backend built with Java 25 and Spring Boot, featuring product, user, cart, and order management. Uses Spring Data JPA, Hibernate, DTOs, H2 Database and PostgreSQL, Lombok, Maven, and Spring Boot Actuator with a layered architecture.



# Docker + PostgreSQL Version

> **Note:** This branch (`docker-postgres`) uses **PostgreSQL with Docker and pgAdmin** instead of the H2 database configuration described above.

## How to Run the Docker + PostgreSQL Version

This project uses **Docker Compose, PostgreSQL, and pgAdmin** for database management.

Before running the Spring Boot application, PostgreSQL must be started using Docker and the required `ecomdb` database must be created in pgAdmin.

### 1. Start Docker Containers

Make sure **Docker Desktop** is running.

Open the terminal in the project root directory:

```bash
docker compose up -d
```

This will download the required Docker images if they are not already available, create the required network and volumes, and start the PostgreSQL and pgAdmin containers.

You can verify that the containers are running with:

```bash
docker ps
```

The following containers should be running:

```text
postgres_container
pgadmin_container
```

### 2. Open pgAdmin

Open a browser and go to:

```text
http://localhost:5050
```

The pgAdmin login page will appear.

Enter the pgAdmin credentials configured in `docker-compose.yml`.

For this project:

```text
Email:    admin
Password: admin
```

Click **Login**.

### 3. Register the PostgreSQL Server

On the left side of pgAdmin, go to:

```text
Services
   ↓
Register
   ↓
Server
```

A **Register - Server** window will open.

#### General Tab

```text
Name: postgres
```

#### Connection Tab

Enter the PostgreSQL connection details configured for the Docker container:

```text
Host name/address:    postgres
Port:                 5432
Maintenance database: postgres
Username:             lohith
Password:             lohith
```

Save the server configuration.

You should then see:

```text
Servers
└── postgres
    └── Databases
        ├── lohith
        └── postgres
```

### 4. Create the `ecomdb` Database

The Spring Boot application is configured to connect to:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecomdb
```

Therefore, the `ecomdb` database must be created.

In pgAdmin:

```text
Servers
└── postgres
    └── Databases
```

Right-click **Databases** and select:

```text
Create → Database
```

In the **General** tab:

```text
Database: ecomdb
```

Click **Save**.

You should now see:

```text
Servers
└── postgres
    └── Databases
        ├── ecomdb
        ├── lohith
        └── postgres
```

### 5. Start the Spring Boot Application

Once Docker and PostgreSQL are running and `ecomdb` has been created, start the Spring Boot application from IntelliJ IDEA.

The application connects to:

```text
PostgreSQL
    ↓
localhost:5432
    ↓
ecomdb
```

The database configuration is located in:

```text
src/main/resources/application.yml
```

### 6. Test the APIs Using Postman

After the Spring Boot application starts successfully, use **Postman** to test the REST APIs.

You can perform operations such as:

* Create products
* Retrieve products
* Update products
* Delete products
* Manage users
* Manage carts
* Manage orders

The application data will be stored in the `ecomdb` PostgreSQL database.

### 7. Stop the Docker Containers

To stop the containers:

```bash
docker compose stop
```

To stop and remove the containers and network:

```bash
docker compose down
```

To remove the containers, network, and PostgreSQL volumes:

```bash
docker compose down -v
```

> **Warning:** `docker compose down -v` removes the PostgreSQL Docker volume and can delete the database data stored in that volume.

## Quick Start

For the `docker-postgres` branch:

```text
1. Start Docker Desktop
        ↓
2. docker compose up -d
        ↓
3. Open http://localhost:5050
        ↓
4. Login to pgAdmin
        ↓
5. Register → Server
        ↓
6. Connect to PostgreSQL
        ↓
7. Create ecomdb
        ↓
8. Start Spring Boot application
        ↓
9. Test APIs using Postman
```

> **Important:** PostgreSQL must be running before starting the Spring Boot application because the application expects the `ecomdb` database to be available at `localhost:5432`.
