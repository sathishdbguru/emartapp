FROM maven:3.9-eclipse-temurin-8 AS build_image
WORKDIR /usr/src/app
COPY . .
RUN mvn install -DskipTests

FROM eclipse-temurin:8-jre-jammy
WORKDIR /usr/src/app
COPY --from=build_image /usr/src/app/target/book-work-0.0.1-SNAPSHOT.jar ./book-work-0.0.1.jar

EXPOSE 9000
ENTRYPOINT ["java", "-jar", "book-work-0.0.1.jar"]