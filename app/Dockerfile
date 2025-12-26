FROM gradle:jdk17-focal AS build
WORKDIR /app
COPY --chown=gradle:gradle . /app
RUN gradle build --no-daemon

FROM openjdk:17-jdk-slim-buster
EXPOSE 8080
RUN mkdir /app
COPY --from=build /app/app/build/libs/*.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]

