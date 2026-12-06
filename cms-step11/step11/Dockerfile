# One container = Spring Boot API + the frontend pages (served from the same address, so no CORS setup).
# Build context is the repository root (the folder that contains complaint-backend and complaint-frontend).

FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY complaint-backend/ complaint-backend/
# Put the frontend inside the Spring Boot JAR and point it to the API on the same address.
COPY complaint-frontend/ complaint-backend/src/main/resources/static/
RUN sed -i "s#API_BASE_URL:'[^']*'#API_BASE_URL:'/api'#" complaint-backend/src/main/resources/static/js/config.js
RUN mvn -B -q -f complaint-backend/pom.xml clean package -DskipTests

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/complaint-backend/target/*.jar app.jar
ENV SPRING_PROFILES_ACTIVE=prod
EXPOSE 8080
ENTRYPOINT ["java", "-Xmx350m", "-jar", "app.jar"]
