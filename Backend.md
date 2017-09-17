## System Requirements

1. Dependencies
```bash
yum -y install glibc-static libstdc++-static
```

2. Enable kernel `user_namespace`

## Dispatcher

Install [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Tomcat8](https://tomcat.apache.org/download-80.cgi)

## Sandbox

```bash
$ sudo apt update
$ sudo apt install software-properties-common
$ sudo add-apt-repository ppa:hnakamur/golang-1.9
$ sudo apt update
$ sudo apt install golang-go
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