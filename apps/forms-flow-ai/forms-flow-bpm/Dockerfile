# Modified by Yichun Zhao and Walter Moar

# Maven build
FROM artifacts.developer.gov.bc.ca/docker-remote/maven:3.6.1-jdk-11-slim AS MAVEN_TOOL_CHAIN

RUN sed -i \
  -e 's|deb.debian.org/debian|archive.debian.org/debian|g' \
  -e 's|security.debian.org/debian-security|archive.debian.org/debian-security|g' \
  /etc/apt/sources.list

RUN apt-get update \
    && apt-get install -y git

RUN git clone -b ${FORMIO_SOURCE_REPO_BRANCH} ${FORMIO_SOURCE_REPO_URL} /bpm/

#RUN cp /bpm/forms-flow-bpm/pom-docker.xml /tmp/pom.xml
RUN cp /bpm/forms-flow-bpm/settings-docker.xml /usr/share/maven/ref/
COPY ./pom-docker.xml /tmp/pom.xml
# COPY ./settings-docker.xml /usr/share/maven/ref/

WORKDIR /tmp/

# This allows Docker to cache most of the maven dependencies
RUN mvn -s /usr/share/maven/ref/settings-docker.xml dependency:resolve-plugins dependency:resolve dependency:go-offline -B
RUN cp -r /bpm/forms-flow-bpm/src/ /tmp/src/

ARG CUSTOM_SRC_DIR=src/

# Override these files they have custom changes in the sbc_divapps directory
COPY ./${CUSTOM_SRC_DIR}/  /tmp/${CUSTOM_SRC_DIR}/
RUN mvn -s /usr/share/maven/ref/settings-docker.xml package



# Final custom slim java image (for apk command see jdk-11.0.3_7-alpine-slim)
FROM artifacts.developer.gov.bc.ca/docker-remote/adoptopenjdk/openjdk11:jdk-11.0.3_7-alpine

ENV JAVA_VERSION jdk-11.0.3+7
ENV JAVA_HOME=/opt/java/openjdk \
    PATH="/opt/java/openjdk/bin:$PATH"
# COPY keycloak-cacert
COPY keycloak-cert/sslcom.crt /tmp/sslcom.crt
RUN keytool -import -trustcacerts \
    -alias sslcom-cert \
    -file /tmp/sslcom.crt \
    -keystore /opt/java/openjdk/lib/security/cacerts \
    -storepass changeit \
    -noprompt

COPY ca-certs/entrust-intermediate.crt /tmp/entrust-intermediate.crt
RUN keytool -import -trustcacerts \
    -alias entrust-intermediate-cert \
    -file /tmp/entrust-intermediate.crt \
    -keystore /opt/java/openjdk/lib/security/cacerts \
    -storepass changeit \
    -noprompt

COPY ca-certs/sectigo-root.crt /tmp/sectigo-root.crt
RUN keytool -import -trustcacerts \
    -alias sectigo-root-cert \
    -file /tmp/sectigo-root.crt \
    -keystore /opt/java/openjdk/lib/security/cacerts \
    -storepass changeit \
    -noprompt

COPY ca-certs/swisssign-root-2022.crt /tmp/swisssign-root-2022.crt
RUN keytool -import -trustcacerts \
    -alias swisssign-root-2022-cert \
    -file /tmp/swisssign-root-2022.crt \
    -keystore /opt/java/openjdk/lib/security/cacerts \
    -storepass changeit \
    -noprompt

EXPOSE 8080
# OpenShift has /app in the image, but it's missing when doing local development - Create it when missing
RUN test ! -d /app && mkdir /app || :
# Add spring boot application
RUN mkdir -p /app
COPY --from=MAVEN_TOOL_CHAIN /tmp/target/forms-flow-bpm.jar ./app
RUN chmod a+rwx -R /app
WORKDIR /app
VOLUME /tmp
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/app/forms-flow-bpm.jar"]