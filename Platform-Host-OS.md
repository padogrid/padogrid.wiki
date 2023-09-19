**[◀️ PadoGrid Configuration Files](PadoGrid-Configuration-Files) :link: [Platform: Docker ▶️](Platform-Docker)**

---

Bundles with the Host OS tag ![Docker](images/padogrid-host-os.drawio.svg) can be installed and run on your host OS. This section provides instructions for installing PadoGrid on your host OS.

## Installing PadoGrid

The following displays the installer usage.

```bash
 curl -fsL https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid \
      | /bin/bash -s -- -?
 ```

The following installs PadoGrid along with Hazelcast OSS. You can install any product listed in the usage output.

```bash
curl -fsSL https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid \
     | /bin/bash -s -- -no-stty -quiet -product hazelcast-oss
```

Once installed, source in `~/.bashrc` or lanuch a new terminal to initialize PadoGrid.

```bash
. ~/.bashrc
```

❗ PadoGrid supports only `bash`. You must open a `bash` terminal.

---

**[◀️ PadoGrid Configuration Files](PadoGrid-Configuration-Files) :link: [Platform: Docker ▶️](Platform-Docker)**
