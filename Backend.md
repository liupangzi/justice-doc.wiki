# System Requirements

## Dependencies

### static compile dependencies

```bash
# yum -y install glibc-static libstdc++-static
```

### cgroup auto release

```bash
# echo 1 > /sys/fs/cgroup/cpu/notify_on_release
# echo 1 > /sys/fs/cgroup/memory/notify_on_release
# echo 1 > /sys/fs/cgroup/pids/notify_on_release
```

## Enable kernel user_namespace

RHEL7/CentOS7 kernel configuration disables user namespaces by default as an "experimental only" feature.

```bash
# grubby --args="user_namespace.enable=1" --update-kernel="$(grubby --default-kernel)"
# reboot
```

## Dispatcher

Install JDK8 and Tomcat8

## Sandbox

Install [Golang](https://golang.org/doc/install)

## OJ Language Support

### Install Python 3.6

yum -y install https://centos7.iuscommunity.org/ius-release.rpm
yum -y install python36u python36u-pip python36u-devel

### Install Perl 6

yum -y install rakudo