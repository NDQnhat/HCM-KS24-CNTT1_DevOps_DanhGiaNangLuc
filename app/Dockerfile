# GD1: build bang gradle co jdk17
FROM gradle:8-jdk17-alpine AS build
WORKDIR /workspace
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN chmod +x gradlew && gradlew dependencies --no-daemon || true
COPY src ./src
RUN ./gradlew bootJar --no-daemon -x test

# GD2: runtime: co jre va file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S nhatndq-group && adduser -S nhatndq -G nhatndq-group
COPY --from=build --chown=nhatndq:nhatndq-group /workspace/build/libs/shoplite.jar app/shoplite.jar
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER nhatndq
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "/app/shoplite.jar" ]