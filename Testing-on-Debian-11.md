# Testing on Debian 11

Partial notes on setup for development/testing on a Debian 11 host.

## Pre-req

```sh
apt-get install openjdk-17-jdk-headless ant tomcat9 maven
# with mysql
apt-get install mariadb mariadb-server
```

```sh
# cf. https://mariadb.com/kb/en/installing-mariadb-connectorj/
git clone --branch 3.0.7 https://github.com/MariaDB/mariadb-connector-j.git ~/mariadb-connector-j
cd ~/mariadb-connector-j
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 mvn -Dmaven.test.skip=true package
```

```sh
git clone --recursive https://github.com/slacmshankar/epicsarchiverap.git ~/epicsarchiverap
cd ~/epicsarchiverap
# with mysql
cp ~/mariadb-connector-j/target/mariadb-java-client-3.0.4.jar lib/
```

See [mysql setup](https://github.com/archiver-appliance/epicsarchiverap/wiki/setup_rhel7_rpms).

## (Re)Build

```sh
mkdir out
TOMCAT_HOME=/usr/share/tomcat9 \
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
ant "-Dwardest=$PWD/out"
```

## Setup

```sh
install -d /path/to/appl-run
cd /path/to/appl-run
```

```sh
ln -s /dev/shm /arch/sts
install -d /arch/mts
install -d /arch/lts
```

```sh
unzip -j /path/to/epicsarchiverap/out/mgmt.war WEB-INF/classes/policies.py WEB-INF/classes/archappl.properties
```

```sh
install -d template/lib
install -d template/conf
cp -r /usr/share/tomcat9/etc/* template/conf/

```

Must edit `template/conf/context.xml` to add RDB `<Resource ... />`.

May edit `template/conf/logging.properties`.

```sh
cat <<EOF > template/lib/log4j.properties
log4j.rootLogger=INFO, console
log4j.logger.org.apache.http=ERROR
log4j.logger.config.org.epics.archiverappliance=INFO

log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%-4r [%t] %-5p %c %x - %m%n
EOF
```

```sh
WARS=/path/to/epicsarchiverap/out

for name in engine etl mgmt retrieval
do
  [ -e $WARS/${name}.war ] || exit 42

  rm -rf ${name}
  cp -r template ${name}
  install -d ${name}/webapps/${name}
  install -d ${name}/lib
  install -d ${name}/temp

  rm -f ${name}/conf/logging.properties
  ln -s ../../logging.properties ${name}/conf/logging.properties

  (cd ${name}/webapps/${name} && jar xf $WARS/${name}.war)

  cp log4j.properties ${name}/lib/
  #ln -s ~mdavidsaver/source/epicsarchiverap/lib/sqlite-jdbc-3.36.0.3.jar ${name}/lib/
done

sed -i -e 's|Connector port="8080"|Connector port="17665"|' mgmt/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17666"|' engine/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17667"|' etl/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17668"|' retrieval/conf/server.xml
```

## Running

Create `run.sh` with:

```
#!/bin/sh
set -e -x

APP="$1"
[ "$APP" ] || exit 42

ROOT=/path/to/appl-run

export JAVA_HOME=/usr/lib/jvm/default-java
export JAVA_OPTS=-Djava.awt.headless=true

export CATALINA_HOME=/usr/share/tomcat9
export CATALINA_BASE=$ROOT/$APP

export ARCHAPPL_APPLIANCES="$ROOT/appliances.xml"
export ARCHAPPL_POLICIES="$ROOT/policies.py"
export ARCHAPPL_PROPERTIES_FILENAME="$ROOT/archappl.properties"
export ARCHAPPL_MYIDENTITY="appliance0"
export ARCHAPPL_SHORT_TERM_FOLDER="$ROOT/sts/ArchiverStore"
export ARCHAPPL_MEDIUM_TERM_FOLDER="$ROOT/mts/ArchiverStore"
export ARCHAPPL_LONG_TERM_FOLDER="$ROOT/lts/ArchiverStore"

PATH="${PATH}:${JAVA_HOME}/bin"
which java

cd "$CATALINA_BASE"

# CATALINA_* environment variables documented in catalina.sh
exec "$CATALINA_HOME"/bin/catalina.sh run
```

Then concurrently run

```sh
./run.sh mgmt
```

```sh
./run.sh etl
```

```sh
./run.sh engine
```

```sh
./run.sh retrieval
```

## Stopping

Interrupt (`Ctrl+c`) in reverse order.  Wait for `engine` to completely exit before interrupting `etl` for correct migration of STS -> MTS.
