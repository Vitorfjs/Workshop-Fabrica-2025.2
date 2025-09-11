FROM maven AS build

WORKDIR /app

COPY . .

RUN mvn clean package 
RUN mv /app/target/hello-docker-1.0-SNAPSHOT.jar /app/target/app.jar

FROM maven

WORKDIR /app

COPY --from=build /app/target/app.jar .
COPY --from=build /app/target .

EXPOSE 8080

ENTRYPOINT [ "java", "-jar", "app.jar" ]