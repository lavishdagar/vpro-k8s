# VProfile Webapp

Visualpathit VProfile is a Java web application packaged as a WAR and built with Maven. It uses Spring Framework, Spring Security, Spring Data JPA, Hibernate, Elasticsearch, RabbitMQ, and MySQL.

## Repository Structure

- `pom.xml` - Maven build configuration
- `src/main/java` - Java source code
- `src/main/resources` - application resources and SQL scripts
- `src/main/webapp` - web assets, JSP views, and Spring XML configuration
- `Docker-files/app/multistage/Dockerfile` - multistage Docker build for the web application
- `.github/workflows/ci.yml` - GitHub Actions pipeline for build, test, Sonar, Docker, and Helm updates

## Prerequisites

- Java 17 or later
- Maven 3.8+
- Docker (for container builds)
- MySQL database
- Optional: Elasticsearch and RabbitMQ for full feature support

## Build

```bash
mvn clean package
```

This produces a WAR file in `target/`.

## Run Locally

The project is configured as a WAR; deploy it to a compatible servlet container such as Apache Tomcat, Jetty, or an application server that supports Jakarta EE.

### Using Jetty Maven plugin

```bash
mvn jetty:run
```

Then open the application in a browser at `http://localhost:8080/`.

## Docker

Build the Docker image using the provided multistage Dockerfile:

```bash
docker build --file Docker-files/app/multistage/Dockerfile --tag vprofile-app:latest .
```

Run the image:

```bash
docker run -p 8080:8080 vprofile-app:latest
```

## CI/CD

The repository includes GitHub Actions workflow at `.github/workflows/ci.yml`.

- `pull_request` on `main` runs Maven build, unit tests, Checkstyle, and SonarQube scan
- `push` to `main` builds and pushes a Docker image to AWS ECR, then updates a Helm chart in a separate repository

## Notes

- Database settings are configured in `src/main/resources/application.properties`
- SQL scripts are located in `src/main/resources/` and `Docker-files/db/`
- Web configuration is in `src/main/webapp/WEB-INF/`
