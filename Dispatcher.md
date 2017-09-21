# JDK and Tomcat

System requires [JDK8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat 8](https://tomcat.apache.org/download-80.cgi)

# Sentry config

- Update conf/catalina.properties with your own Sentry DSN
```
sentry.dsn=${DSN}
```

# Deploy .war and start Tomcat
```bash
bin/startup.sh
```