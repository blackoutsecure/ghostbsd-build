ghostbsd-build
==============
Live media creator for GhostBSD distribution

## Introduction
The purpose of this tool is to quickly generate live images for GhostBSD.

## Features
* Build GhostBSD from packages
* Mate, XFCE, Kde Plasma 6 desktop environments
* Hybrid DVD/USB image
* Supports both `amd64` and `aarch64` (arm64) hosts

## Graphics support
* Compatible with VirtualBox, VMware, NVIDIA graphics out of box
* SCFB support with automatic best resolution for UEFI enabled systems with Intel/AMD graphics

## System requirements
* Latest version of GhostBSD 
* 20GB of free disk space
* 4GB of free memory

Note: GhostBSD 22.01.12 and later should be used to build ISO.

## Initial setup
Install the required packages:
```
pkg install git transmission-utils rsync
```
Make sure to have linux64 kernel module loaded (amd64 hosts only -- the
Linuxulator is not available on aarch64 and is skipped automatically when
building on arm64):
```
kldload linux64
sysrc -f /etc/rc.conf kld_list="linux64"
```
Clone the repo:
```
git clone https://www.github.com/ghostbsd/ghostbsd-build.git
```
## Starting a build
#### Enter the directory for running the LiveCD build script:
```
cd ghostbsd-build
```

#### To build a GhostBSD with __MATE__ as default desktop
```
./build.sh -d mate -b unstable
```
or
```
./build.sh -d mate -b release
```

#### (Option) To build GhostBSD with __XFCE__ as default desktop
```
./build.sh -d xfce -b unstable
```   
#### (Option) To build GhostBSD with __KDE Plasma 6__ as default desktop
```
./build.sh -d plasma -b unstable
```   

#### (Option) To build GhostBSD with __Gershwin__ as default desktop
```
./build.sh -d gershwin -b unstable
```   

## Building for aarch64 (arm64)
The build script auto-detects the host architecture, so running it on an
aarch64 GhostBSD machine will produce a UEFI-only ARM64 ISO without any
extra flags. To force a specific architecture explicitly use `-a`:
```
./build.sh -d mate -b unstable -a aarch64
```
Notes for aarch64 builds:
* `aarch64` is an alias for `arm64`; both values are accepted.
* Cross-arch builds are not supported -- pkg(8) resolves `${ABI}` from the
  build host, so an amd64 host cannot produce an aarch64 ISO and vice versa.
* The resulting ISO is named `GhostBSD-<version>-aarch64.iso` and is UEFI-only
  (there is no legacy BIOS boot path on arm64). The image can be written to a
  USB stick with `dd` exactly like the amd64 ISO.
* Per-arch package overrides live in `packages/<name>.aarch64`,
  `packages/vital/<name>.aarch64`, and `boot/loader.conf.aarch64`. To customise
  any list for arm64, edit the `.aarch64` variant rather than the canonical
  file.
* The Linuxulator (`linux`/`linux64`), the `hgame` Hyper-V helper, the
  `xlibre-virtualbox-ose-additions-72` / `open-vm-tools` packages and the
  out-of-tree NVIDIA / `egl-x11` X drivers are amd64-only and are skipped
  automatically.

## Burn an image to cd:
```
cdrecord /usr/local/ghostbsd-build/iso/GhostBSD-22.01.12.iso
```

## Write an image to usb stick:
```
dd if=/usr/local/ghostbsd-build/iso/GhostBSD-22.01.12.iso of=/dev/da0 bs=4m
```
