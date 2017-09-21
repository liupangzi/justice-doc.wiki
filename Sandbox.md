# Install Go

See [here](https://golang.org/doc/install)

# Upgrade kernel with CLONE_NEWUSER

CentOS 7's default kernel disabled CLONE_NEWUSER for security reasons, follow step 1 of [This article](https://www.vultr.com/docs/how-to-deploy-google-bbr-on-centos-7) to upgrade kernel to 4.x to enable it.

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
# apt install -y gcc g++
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