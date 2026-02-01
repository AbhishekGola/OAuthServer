# Spring Boot OAuth2/OIDC Authorization Server

This project implements an OAuth2/OIDC Authorization Server using Spring Boot. It supports:
- Authorization Code Grant with PKCE
- private_key_jwt client authentication
- Client Credentials Grant
- Refresh Token Grant
- Token issuance and validation
- Token/state persistence in Cassandra

## Tech Stack
- Java
- Spring Boot
- Spring Authorization Server
- Apache Cassandra

## Features
- OAuth2 Authorization Server (RFC 6749, OIDC)
- PKCE support for public clients
- private_key_jwt for confidential clients
- Cassandra-backed token and state storage

## Getting Started
1. Configure Cassandra connection in `application.yml`.
2. Build and run the application.
3. Register OAuth2 clients as needed.

## Running in Development

1. Ensure Cassandra is running and accessible with the configuration in `src/main/resources/application.yml`.
2. Build the project:
	```sh
	mvn clean package
	```
3. Run the application:
	```sh
	mvn spring-boot:run
	```
	or
	```sh
	java -jar target/oauthserver-0.0.1-SNAPSHOT.jar
	```

The server will start on [http://localhost:9000](http://localhost:9000).

## Deployment

1. Build the JAR:
	```sh
	mvn clean package
	```
2. Copy the JAR (`target/oauthserver-0.0.1-SNAPSHOT.jar`) to your server.
3. Ensure Cassandra is accessible from the deployment environment.
4. Set any required environment variables or update `application.yml` for production settings.
5. Start the server:
	```sh
	java -jar oauthserver-0.0.1-SNAPSHOT.jar
	```

## Note
This is a starter template. You must update client registration, security, and Cassandra settings as per your environment.
