# HowTo Install NodeJS on RaspberryPi from a tarball

this article shows an easy method to install NodeJS on RaspberryPi-OS from a tarball,
instead using a package manager.


## Description

package manager of operating systems, most probable do not provide the latest version of NodeJS available.
this article shows an easy method to install and update the latest version of NodeJS on Linux from a downloaded tarball.

## Getting Started

this installation method has been tested for multiple versions of NodeJS on RaspberryPi-OS and Debian.
all Linux commands used in this article are part of the standard installation of RaspberryPi-OS.
consider to save your precious data to an external media before continuing.
follow these instructions carefully at your own risk.


## Dependencies

in this article the following RaspberryPi-OS version has been used:
```
> uname -a
Linux hostname 6.1.21-v8+ #1642 SMP PREEMPT Mon Apr  3 17:24:16 BST 2023 aarch64 GNU/Linux
```

next get the current architecture of your RaspberryPi (arm32 or arm64)...
```
> uname -m
arm64
```

download the appropriate tarball for your architecture from the official website of NodeJS.
https://nodejs.org

unofficial nigthly builds of NodeJS tarballs can be downloaded here:
https://unofficial-builds.nodejs.org/download/release

if Nodejs has been installed on your RaspberryPi through the package manager, remove it first!


## Installing NodeJS

install NodeJS using the downloaded tar-ball:

```
> su
# remove old symlinks if existing...
> rm /usr/bin/node
> rm /usr/bin/npm

# copy the tarball to its selected home directory...
> cp node-v26.14.0-linux-arm64.tar.gz /opt

# extract the tar-ball...
> cd /opt
> tar xvfz node-v26.14.0-linux-arm64.tar.gz

# setup the symlinks for node and npm...
> su
> ln -s /opt/node-v26.14.0-linux-arm64/bin/node  /usr/bin/node
> ln -s /opt/node-v26.14.0-linux-arm64/bin/npm  /usr/bin/npm

# check the installed version...
> node -v
v26.14

> npm -v
...

# finally the installation is complete and NodeJS is ready to go...
```


## Removing NodeJS

in case NodeJS needs to be removed which has been installed using a tarball, do the following:

```
> su
> rm -rf /opt/node-v26.14.0-linux-arm64

# remove the symlinks...
> rm /usr/bin/node
> rm /usr/bin/npm
```


## Switching to another installed NodeJS version

to switch to another installed version of NodeJS just relocate the symlinks:
```
# move the symlink to another version...
> ln -s /opt/node-v26.14.0-linux-arm64/bin/node  /usr/bin/node
> ln -s /opt/node-v26.14.0-linux-arm64/bin/npm  /usr/bin/npm
```


advantage of this installation method:
* multiple versions of NodeJS can be installed on the filesystem.
* easy switching to another installed NodeJS version without de-installation.
* easy installation.
* easy removal.


## Acknowledgments

https://nodejs.org

my inspirations:
* NodeJS.


