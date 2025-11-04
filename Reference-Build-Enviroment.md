The best distribution to use for compiling meta-rdk-bsp-arm is **Debian 12**.

You may experience issues related to AppArmor when using recent versions of Ubuntu (such as 24.04), even if you are using a different distribution under a container.

This is one example of an AppArmor related issue:
```
Traceback (most recent call last):
  File "/build/openembedded-core/bitbake/bin/bitbake-worker", line 268, in child
    bb.utils.disable_network(uid, gid)
  File "/build/openembedded-core/bitbake/lib/bb/utils.py", line 1653, in disable_network
```

Please see the following articles for more information and potential workarounds:

* [Workaround for uid_map error on Ubuntu 24.04](https://lists.yoctoproject.org/g/yocto/topic/workaround_for_uid_map_error/106192359)
* [Ubuntu bug #2056555: Allow bitbake to create user namespace](https://bugs.launchpad.net/ubuntu/+source/apparmor/+bug/2056555)


This container image is used as a reference compile host:

```
FROM debian:12

RUN apt-get update && \
    apt-get install -y \
    gawk wget git diffstat unzip texinfo gcc \
    build-essential chrpath socat cpio python-is-python3 python3 python3-pip \
    python3-pexpect xz-utils debianutils iputils-ping python3-git \
    python3-jinja2 python3-subunit zstd liblz4-tool file locales libacl1 \
    qemu-utils curl && \
    apt-get clean && \
    localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8

RUN mkdir -p /usr/local/bin/ && \
    curl https://storage.googleapis.com/git-repo-downloads/repo -o /usr/local/bin/repo && \
    chmod +x /usr/local/bin/repo

RUN \
    groupadd builder && \
    useradd \
	--create-home --home-dir /builder \
	--comment "Build user" \
	--gid builder --shell /bin/bash builder && \
    mkdir -p /builder/.ssh

RUN chown -R builder:builder /builder

USER builder
```