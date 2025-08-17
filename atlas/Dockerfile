FROM openjdk:8-jdk

ENV ATLAS_VERSION=2.3.0
ENV ATLAS_HOME=/opt/atlas

RUN apt-get update && apt-get install -y wget unzip net-tools

RUN wget https://archive.apache.org/dist/atlas/${ATLAS_VERSION}/apache-atlas-${ATLAS_VERSION}-sources.tar.gz && \
    tar -xzf apache-atlas-${ATLAS_VERSION}-sources.tar.gz && \
    ls -l && \
    mv apache-atlas-sources-${ATLAS_VERSION} ${ATLAS_HOME} && \
    rm apache-atlas-${ATLAS_VERSION}-sources.tar.gz

WORKDIR $ATLAS_HOME

CMD ["bin/atlas_start.py"]

