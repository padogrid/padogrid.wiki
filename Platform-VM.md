**[◀️ Platform: Kubernetes](Platform-Kubernetes) :link: [Integrated Tools  ▶️](Integrated-Tools)**

---

Bundles with the VM tag ![Docker](images/padogrid-vm.drawio.svg) can be installed and run on VMs. This section provides instructions for installing PadoGrid on VMs.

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

**[◀️ Platform: Kubernetes](Platform-Kubernetes) :link: [Integrated Tools  ▶️](Integrated-Tools)**
