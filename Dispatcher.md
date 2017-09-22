# JDK and Tomcat

System requires [JDK8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat 8](https://tomcat.apache.org/download-80.cgi)

# update config

- Update conf/catalina.properties with your own Sentry DSN
```
sentry.dsn=${DSN}
```

- Add `spring.profiles.active=local` or `spring.profiles.active=test` for development environment or test environment before starting tomcat;

- Update `application-*.properties` for each environment.

# Deploy .war and start Tomcat
```bash
bin/startup.sh
```