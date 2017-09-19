# System Requirements

## Dependencies

### static compile dependencies

```bash
# yum -y install glibc-static libstdc++-static
```

### cgroup auto release (See [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/sec-common_tunable_parameters))

> warning: replace ${BASEDIR} below, e.g. /opt/justice-sandbox

```bash
# echo 1 > /sys/fs/cgroup/cpu/notify_on_release
# echo 1 > /sys/fs/cgroup/memory/notify_on_release
# echo 1 > /sys/fs/cgroup/pids/notify_on_release

# echo "${BASEDIR}/bin/clean_cpu_cgroup.sh" > /sys/fs/cgroup/cpu/release_agent
# echo "${BASEDIR}/bin/clean_memory_cgroup.sh" > /sys/fs/cgroup/memory/release_agent
# echo "${BASEDIR}/bin/clean_pids_cgroup.sh" > /sys/fs/cgroup/pids/release_agent
```

### enable kernel user_namespace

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