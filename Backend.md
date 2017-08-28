## Dispatcher

Install [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat8](https://tomcat.apache.org/download-80.cgi)

## Sandbox

Install [Go](https://golang.org/doc/install#tarball)

## Enable `user_namespace`

```bash
# grubby --args="user_namespace.enable=1" --update-kernel="$(grubby --default-kernel)"
# reboot
```

## OJ Language Support

Install Python 3.6

```bash
yum -y install https://centos7.iuscommunity.org/ius-release.rpm
yum -y install python36u python36u-pip python36u-devel
```

Install Perl 6

```bash
yum -y install rakudo
```