# Image Java
FROM eclipse-temurin:17-jdk-jammy

# Dossier de travail
WORKDIR /app

# Copier le jar
COPY target/springdocker-0.0.1-SNAPSHOT.jar app.jar

# Port exposé
EXPOSE 8085

# Lancer l'application
ENTRYPOINT ["java", "-jar", "app.jar"]