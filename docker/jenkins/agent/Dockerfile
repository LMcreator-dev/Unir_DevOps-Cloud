# Imagen base del agente de Jenkins
FROM jenkins/inbound-agent:jdk21

# Cambiar a root para instalar dependencias
USER root

# Instalar dependencias necesarias
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-venv \
        git \
        curl && \
        apt-get clean && \
        rm -rf /var/lib/apt/lists/* 

# Definir la versión de WireMock que se descargará
ARG WIREMOCK_VERSION=3.13.3
# Variable de entorno para definir el directorio de instalación de WireMock
ENV WIREMOCK_HOME=/opt/wiremock
#Crear directorio para WireMock
RUN mkdir -p "${WIREMOCK_HOME}" && \
    curl -fsSL "https://repo.maven.apache.org/maven2/org/wiremock/wiremock-standalone/${WIREMOCK_VERSION}/wiremock-standalone-${WIREMOCK_VERSION}.jar" \
    -o "${WIREMOCK_HOME}/wiremock.jar"

# Definir la versión de JMETER que se descargará
ARG JMETER_VERSION=5.6.3
# Variable de entorno para definir el directorio de instalación de JMETER
ENV JMETER_HOME=/opt/jmeter
#Crear directorio para JMETER
RUN mkdir -p "${JMETER_HOME}" && \
    curl -fsSL "https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz" \
    -o "/tmp/jmeter.tgz" && \
    tar -xzf "/tmp/jmeter.tgz" -C "${JMETER_HOME}" --strip-components=1 && \
    rm -f "/tmp/jmeter.tgz"

# Agregar JMETER al PATH
ENV PATH="${JMETER_HOME}/bin:${PATH}"

# Crear un entorno virtual Python para las herramientas de CI
ENV VIRTUAL_ENV=/opt/venv

RUN python3 -m venv "${VIRTUAL_ENV}" && \
    "${VIRTUAL_ENV}/bin/python" -m pip install --no-cache-dir \
        flask \
        pytest \
        coverage \
        flake8 \
        bandit

# Incorporar los ejecutables de Python al PATH
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"

# Cambiar a USER jenkins para ejecutar el agente de Jenkins
USER jenkins



