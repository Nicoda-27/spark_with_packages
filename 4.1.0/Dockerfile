FROM apache/spark:4.1.0 AS build

WORKDIR /opt/spark/install

RUN wget https://dlcdn.apache.org/ant/binaries/apache-ant-1.10.18-bin.tar.gz && \
    tar xzvf apache-ant-1.10.18-bin.tar.gz && \
    wget https://dlcdn.apache.org/ant/ivy/2.6.0/apache-ivy-2.6.0-bin.tar.gz && \
    tar xzvf apache-ivy-2.6.0-bin.tar.gz

RUN cp apache-ivy-2.6.0/ivy-2.6.0.jar apache-ant-1.10.18/lib/

ENV ANT_HOME=/opt/spark/install/apache-ant-1.10.18
ENV PATH=$PATH:$ANT_HOME/bin

WORKDIR /opt/spark/packages/spark_connect

COPY build.xml /opt/spark/packages/spark_connect/build.xml
COPY 4.1.0/ivy.xml /opt/spark/packages/spark_connect/ivy.xml
COPY 4.1.0/ivysettings.xml /opt/spark/packages/spark_connect/ivysettings.xml

RUN ant resolve -Divy.home=/tmp

FROM apache/spark:4.1.0
COPY --from=build /tmp/cache /tmp
