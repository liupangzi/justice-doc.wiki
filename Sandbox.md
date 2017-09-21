# Install Go

See [here](https://golang.org/doc/install)

# Enable kernel user_namespace

CentOS 7 kernel configuration disables user namespaces by default as an "experimental only" feature, we have to re-open it.

```bash
# grubby --args="user_namespace.enable=1" --update-kernel="$(grubby --default-kernel)"
# reboot
```

# Deploy project

- Download project
```bash
# cd /opt && git clone https://github.com/liupangzi/justice-sandbox.git
```

- Compile
```bash
# cd /opt/justice-sandbox && ./build.sh
```

- CGroup auto release (See [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/sec-common_tunable_parameters))

> warning: replace ${BASEDIR} below with your own path, e.g. /opt/justice-sandbox

```bash
# echo 1 > /sys/fs/cgroup/cpu/notify_on_release
# echo 1 > /sys/fs/cgroup/memory/notify_on_release
# echo 1 > /sys/fs/cgroup/pids/notify_on_release

# echo "${BASEDIR}/bin/clean_cpu_cgroup.sh" > /sys/fs/cgroup/cpu/release_agent
# echo "${BASEDIR}/bin/clean_memory_cgroup.sh" > /sys/fs/cgroup/memory/release_agent
# echo "${BASEDIR}/bin/clean_pids_cgroup.sh" > /sys/fs/cgroup/pids/release_agent
```

# OJ Language Support

### C/C++

```bash
# yum -y install gcc gcc-c++ glibc-static libstdc++-static
```

### Python 3.6

```bash
# yum -y install https://centos7.iuscommunity.org/ius-release.rpm
# yum -y install python36u python36u-pip python36u-devel
```

### Perl 6

```bash
# yum -y install rakudo
```