(1) Changed spring-boot project's pom.xml packaging from "war" to "jar"<br>
(2) Maven Package the project used STS Run > Run Configuration > New > Maven , workspace mvn clean package <br>
(3) package created MyWebsite-0.0.1-SNAPSHOT.jar file inside target folder<br>
(4) Created Dockerfile file inside project<br>

FROM OpenJDK:17-alpine<br>
WORKDIR /app<br>
COPY target/MyWebsite-0.0.1-SNAPSHOT.jar /app/my-spring-boot-app.jar<br>
EXPOSE 8080<br>
ENTRYPOINT ["java" "-jar" "/app/my-spring-boot-app.jar"]<br>

(5) Build Dockerfile, so that image will be added docker local library<br>
docker build -t my-spring-boot-app .<br>

(6) Tag the local library for versioning<br>
docker tag my-spring-boot-app:latest varghese25/my-spring-boot-app:1.0.1<br>

(7) Push tag to Hub<br>
docker push varghese25/my-spring-boot-app:1.0.1<br>