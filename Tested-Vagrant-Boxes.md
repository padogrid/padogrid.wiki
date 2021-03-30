**[◀️  Understanding PadoGrid Pods](Understanding-PadoGrid-Pods) :link: [VM-Enabled Pods ▶️](VM-Enabled-Pods)**

---

## Vagrant Boxes

The following Vagrant boxes have been tested with PadoGrid.

| Box                  | Version    | Size   | Description                                  |
| -------------------- | ---------- | ------ | -------------------------------------------- |
| ubuntu/trusty64      | 14.04 LTS  | 428 MB | Official Ubuntu Server Trusty Tahr build     |
| ubuntu/bionic64      | 18.04 LTS  | 323 MB | Official Ubuntu Bionic Beaver build          |
| hashicorp/bionic64   | 18.04 LTS  | 494 MB | A standard Ubuntu 64-bit box                 |
| ARTACK/debian-jessie | 8.11.1     | 692 MB | A generic Debeian Jessie image 64-bit        | 
| generic/centos8      | 8.3        | 975 MB | A generic CentOS image                       |

## Examples

### Ubuntu 14.04 LTS

```bash
create_pod -quiet \
  -box ubuntu/trusty64 \
  -pod ubuntu_trusty \
  -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Ubuntu 18.04 LTS

```bash
create_pod -quiet \
  -box ubuntu/bionic64 \
  -pod ubuntu_bionic \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Hashicorp Ubuntu 18.04 LTS

```bash
create_pod -quiet \
  -box hashicorp/bionic64 \
  -pod ubuntu_bionic \
  -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### ARTACK Debian 8.11.1

```bash
create_pod -quiet \
  -box ARTACK/debian-jessie \
  -pod debian_jessie \
  -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Generic CentOS8

The generic/centos8 box is large and takes more time to install.

```bash
create_pod -quiet \
  -box generic/centos8 \
  -pod centos8 \
  -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

## VirtualBox Guest Addition

PadoGrid pods mount shared directories and therefore require the VirtualBox Guest Addition plugin installed. If the Vagrant box does not include the Guest Addition plugin then install the **vbguest** plugin as shown below before running the `build_pod` command. This plugin allows PadoGrid to automatically install the Guest Addtion plugin if it is not installed.

```bash
# Install vbguest plugin
vagrant plugin install vagrant-vbguest

# List installed Vagrant plugins
vagrant plugin list
```

## Unsuccessful Box Installtions

| Box                  | Version    | Size   | Description                               |
| -------------------- | ---------- | ------ | ----------------------------------------- |
| debian/jessie64      | 8.11.1     | 391 MB | A generic Debeian Jessie image 64-bit     | 

### Debian 8.11.1

```bash
create_pod -quiet \
  -box debian/jessie64 \
  -pod debian_jessie \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

The `debian/jessie64` box does not include the Guest Additon plugin. Even after installing the `vagrant-vbguest` plugin as described in the previous section, unforunately, this box fails with the following error messages.

```console
The following SSH command responded with a non-zero exit status.
Vagrant assumes that this means the command failed!
umount /mnt
Stdout from the command:
Stderr from the command:
umount: /mnt: not mounted
```

---

**[◀️  Understanding PadoGrid Pods](Understanding-PadoGrid-Pods) :link: [VM-Enabled Pods ▶️](VM-Enabled-Pods)**
