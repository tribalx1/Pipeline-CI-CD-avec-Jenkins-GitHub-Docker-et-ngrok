FROM eclipse-temurin:17-jdk-jammy

WORKDIR /App

COPY target/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
