**[◀️  Understanding PadoGrid Pods](Understanding-PadoGrid-Pods) :link: [VM-Enabled Pods ▶️](VM-Enabled-Pods)**

---

## Vagrant Boxes

The following Vagrant boxes have been tested with PadoGrid.

| Box                  | Version    | Size   | Description                               |
| -------------------- | ---------- | ------ | ----------------------------------------- |
| ubuntu/bionic64      | 18.04 LTS  | 323 MB | Official Ubuntu Bionic Beaver build       |
| ubuntu/trusty64      | 14.04 LTS  | 428 MB | Official Ubuntu Server Trusty Tahr build  |
| hashicorp/bionic64   | 18.04 LTS  | 494 MB | A standard Ubuntu 64-bit box              |
| ARTACK/debian-jessie | 8.11.1     | 692 MB | A generic Debeian Jessie image 64-bit     | 


## Examples

### Ubuntu 18.04 LTS

```bash
create_pod -quiet \
  -box hashicorp/bionic64 \
  -pod ubuntu_bionic \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Ubuntu 14.04 LTS

```bash
create_pod -quiet \
  -box ubuntu/trusty64 \
  -pod ubuntu_trusty \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Hashicorp Ubuntu 18.04 LTS

```bash
create_pod -quiet \
  -box hashicorp/bionic64 \
  -pod ubuntu_bionic \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

### Debian 8.11.1

```bash
create_pod -quiet \
  -box ARTACK/debian-jessie \
  -pod debian_jessie \
  -pm 1024 -nm 1024 -count 2 \
  -dir /Users/dpark/Padogrid/products/linux
```

---

**[◀️  Understanding PadoGrid Pods](Understanding-PadoGrid-Pods) :link: [VM-Enabled Pods ▶️](VM-Enabled-Pods)**
