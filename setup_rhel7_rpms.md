# Setup Archiver Appliance on a RHEL7 or CentOS7 Host

## Admin notes after install
start/stop with systemd 'archappl.service'.

Uses RPMs for tomcat (must remain 7) and mysql connector

Custom configuration in:

- /etc/archappl
- /etc/tomcat/tomcat.conf
- /var/lib/tomcats/{mgmt,etl,engine,retrieval}

Archive data stored via '/arch/{sts,mts,lts}' which may be symlinks.

# Installation process

## Install Dependencies

Install RPMs for runtime dependencies, and starting the RDB.

```sh
yum install tomcat mysql-connector-java mariadb mariadb-server
systemctl start mariadb.service

# choose root PW (or none)
# limit root to localhost recommended
mysql_secure_installation

# Recommended to change final 'archappl' to a different password
# must also change below in '<Resource name="jdbc/archappl"'
mysql --user=root --password=***** <<EOF
CREATE DATABASE archappl;
GRANT ALL ON archappl.* TO 'archappl' identified by 'archappl';
EOF
```

## Download AA

Download and unpack [Archive Appliance release tar](https://github.com/slacmshankar/epicsarchiverap/releases).

Further instructions assume the contents of this tar are present in the current working directory.

## Initialize the database schema.

```
unzip -j mgmt.war install/archappl_mysql.sql
mysql --database=archappl --user=archappl --password=archappl < archappl_mysql.sql
```

## Prepare configuration

We will place some archiver wide configuration under `/etc/archappl`.
Defaults are populated.

```
install -d /etc/archappl
unzip -j mgmt.war WEB-INF/classes/policies.py
unzip -j mgmt.war WEB-INF/classes/archappl.properties
cp policies.py archappl.properties /etc/archappl/
```

The `appliances.xml` is holds configuration needed
to allow the four archiver processes to communication.
It is also returned to clients, so it will be necessary
to __replace__ `localhost` with the actual system host name
before clients on other hosts can retrieve data.

```sh
cat > /etc/archappl/appliances.xml <<EOF
 <appliances>
   <appliance>
     <identity>appliance0</identity>
     <cluster_inetport>localhost:16670</cluster_inetport>
     <mgmt_url>http://localhost:17665/mgmt/bpl</mgmt_url>
     <engine_url>http://localhost:17666/engine/bpl</engine_url>
     <etl_url>http://localhost:17667/etl/bpl</etl_url>
     <retrieval_url>http://localhost:17668/retrieval/bpl</retrieval_url>
     <data_retrieval_url>http://localhost:17668/retrieval</data_retrieval_url>
   </appliance>
 </appliances>
EOF
```

## RDB Client configuration

The contents of `tomcat.conf` are used by systemd to populate
environment variables in all four archiver processes.

```sh
cat >> /etc/tomcat/tomcat.conf <<EOF
ARCHAPPL_APPLIANCES="/etc/archappl/appliances.xml"
ARCHAPPL_POLICIES="/etc/archappl/policies.py"
ARCHAPPL_PROPERTIES_FILENAME="/etc/archappl/archappl.properties"
ARCHAPPL_MYIDENTITY="appliance0"
ARCHAPPL_SHORT_TERM_FOLDER="/arch/sts/ArchiverStore"
ARCHAPPL_MEDIUM_TERM_FOLDER="/arch/mts/ArchiverStore"
ARCHAPPL_LONG_TERM_FOLDER="/arch/lts/ArchiverStore"
EOF
fi
```

Edit `/etc/tomcat/context.xml` and place the following just before the `</Context>`
tag at the end of the file.
Note that this is only a shortcut to avoid editing all /var/lib/tomcats/*/conf/context.xml
after the later copy step.

```xml
<Resource name="jdbc/archappl"
      auth="Container"
      type="javax.sql.DataSource"
      factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
      username="archappl"
      password="archappl" 
      testWhileIdle="true"
      testOnBorrow="true"
      testOnReturn="false"
      validationQuery="SELECT 1"
      validationInterval="30000"
      timeBetweenEvictionRunsMillis="30000"
      maxActive="10" 
      minIdle="2" 
      maxWait="10000" 
      initialSize="2"
      removeAbandonedTimeout="60"
      removeAbandoned="true"
      logAbandoned="true"
      minEvictableIdleTimeMillis="30000" 
      jmxEnabled="true"
      driverClassName="com.mysql.jdbc.Driver"
      url="jdbc:mysql://localhost:3306/archappl"
 />
```



### Tomcat instance setup

Run the following to create and copy the default tomcat
configuration for each of the four archiver processes.

```sh
for name in engine etl mgmt retrieval
do
  # Wipe result of previous run.
  # No data or configuration present, except maybe site customization of HTML ui elements.
  rm -rf /var/lib/tomcats/${name}

  for dname in webapps logs temp work lib
  do
    install -d -d /var/lib/tomcats/${name}/${dname}
  done
  cp -r /etc/tomcat /var/lib/tomcats/${name}/conf

  cp ${name}.war /var/lib/tomcats/${name}/webapps

  chown -R tomcat:tomcat /var/lib/tomcats/${name}

  # cf. default for common.loader=
  # in conf/catalina.properties
  ln -s /usr/share/java/mysql-connector-java.jar /var/lib/tomcats/${name}/lib/
done
```

It is necessary for these four copies to use different TCP ports.

```sh
sed -i -e 's|Server port="8005"|Server port="8010"|' /var/lib/tomcats/mgmt/conf/server.xml
sed -i -e 's|Server port="8005"|Server port="8011"|' /var/lib/tomcats/engine/conf/server.xml
sed -i -e 's|Server port="8005"|Server port="8012"|' /var/lib/tomcats/etl/conf/server.xml
sed -i -e 's|Server port="8005"|Server port="8013"|' /var/lib/tomcats/retrieval/conf/server.xml

# AJP connector may be optional?
sed -i -e 's|port="8009"|port="8020"|' /var/lib/tomcats/mgmt/conf/server.xml
sed -i -e 's|port="8009"|port="8021"|' /var/lib/tomcats/engine/conf/server.xml
sed -i -e 's|port="8009"|port="8022"|' /var/lib/tomcats/etl/conf/server.xml
sed -i -e 's|port="8009"|port="8023"|' /var/lib/tomcats/retrieval/conf/server.xml

sed -i -e 's|Connector port="8080"|Connector port="17665"|' /var/lib/tomcats/mgmt/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17666"|' /var/lib/tomcats/engine/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17667"|' /var/lib/tomcats/etl/conf/server.xml
sed -i -e 's|Connector port="8080"|Connector port="17668"|' /var/lib/tomcats/retrieval/conf/server.xml
```