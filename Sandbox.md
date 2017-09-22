# Install Go

See [here](https://golang.org/doc/install)

# Deploy project

- Checkout project in `/opt`
```bash
# cd /opt
# git clone https://github.com/liupangzi/justice-sandbox.git
```

- Compile
```bash
# cd /opt/justice-sandbox
# ./build.sh
```

- CGroup auto release (See [here](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/sec-common_tunable_parameters))

```bash
# echo 1 > /sys/fs/cgroup/cpu/notify_on_release
# echo 1 > /sys/fs/cgroup/memory/notify_on_release
# echo 1 > /sys/fs/cgroup/pids/notify_on_release

# echo "/opt/justice-sandbox/bin/clean_cpu_cgroup.sh" > /sys/fs/cgroup/cpu/release_agent
# echo "/opt/justice-sandbox/bin/clean_memory_cgroup.sh" > /sys/fs/cgroup/memory/release_agent
# echo "/opt/justice-sandbox/bin/clean_pids_cgroup.sh" > /sys/fs/cgroup/pids/release_agent
```

# OJ Language Support

### C/C++

```bash
# apt install -y gcc g++
```

### Python 3.6

TO be done

### Perl 6

TO be done