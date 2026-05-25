FROM openjdk:22-rc-oracle

LABEL maintainer="Lezz"

VOLUME /tmp

EXPOSE 8081

ARG JAR_FILE=target/demopg-0.0.1-SNAPSHOT.jar
ADD ${JAR_FILE} antlr-api.jar

ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/antlr-api.jar"]