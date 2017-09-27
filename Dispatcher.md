# JDK and Tomcat

- System requires [JDK8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat 8](https://tomcat.apache.org/download-80.cgi)

- Update `conf/catalina.properties`, ${ENV} must one of `local`, `test` or `prod`:
```
+ sentry.dsn=${DSN}
+ spring.profiles.active=${ENV}
```

- Update `application-*.properties` for each environment.

# Deploy .war and start Tomcat
```bash
# mkdir -p /var/log/justice/code
# bin/startup.sh
```