## System Requirements

1. Dependencies
```bash
yum -y install glibc-static libstdc++-static
```

2. Enable kernel `user_namespace`

RHEL7/CentOS7 kernel configuration disables user namespaces by default as an "experimental only" feature.

```bash
# grubby --args="user_namespace.enable=1" --update-kernel="$(grubby --default-kernel)"
# reboot
```

## Dispatcher

Install [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat8](https://tomcat.apache.org/download-80.cgi)

## Sandbox

Install [Go](https://golang.org/doc/install#tarball)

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