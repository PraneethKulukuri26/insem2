# Multi-stage Dockerfile for Spring Boot backend
# Builds the application with Maven and produces a slim runtime image.

FROM maven:3.9.4-eclipse-temurin-17 AS builder
WORKDIR /app

# Copy pom and download dependencies (cache)
COPY pom.xml ./
RUN mvn -B -DskipTests dependency:go-offline

# Copy source and build
COPY src ./src
RUN mvn -B -DskipTests package

## Runtime image
FROM openjdk:17-jdk-slim
WORKDIR /app

# Copy the Spring Boot fat jar (the exact name may vary; use glob)
COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080
ENV JAVA_OPTS=""

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]
