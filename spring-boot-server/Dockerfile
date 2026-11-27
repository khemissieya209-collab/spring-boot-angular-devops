FROM eclipse-temurin:11-jre-alpine
EXPOSE 8082
COPY target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
