FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70.0", "-jar", "/app/app.jar"]
