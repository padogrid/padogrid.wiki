**[◀️ KryoSerializer Generator](KryoSerializer-Generator) :link: [Platform: VM ▶️](Platform-VM)**

---

*![Docker](images/padogrid-host-os.drawio.svg) This section provides instructions for installing PadoGrid on your host OS.*

✏️  *PadoGrid installation steps for the host OS and VM are identical.*

---

## Installing PadoGrid

The following displays the installer usage.

```bash
 curl -fsL https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid \
      | /bin/bash -s -- -?
 ```

The following installs PadoGrid along with Hazelcast OSS. You can install any product listed in the usage output by the specifying `-product` option.

```bash
curl -fsSL https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid \
     | /bin/bash -s -- -no-stty -quiet -product hazelcast-oss
```

The `-product` option takes one of the following.

```console
confluent
derby
geode
grafana-enterprise
grafana-oss
hadoop
hazelcast-desktop
hazelcast-enterprise
hazelcast-mc
hazelcast-oss
jet-enterprise
jet-oss
kafka
mosquitto
pado
padodesktop
padoeclipse
padogrid
padoweb
prometheus
redis-oss
snappydata
spark
```

Once installed, source in `~/.bashrc` or lanuch a new terminal to initialize PadoGrid.

```bash
. ~/.bashrc
```

❗ PadoGrid supports only `bash`. You must open a `bash` terminal to use PadoGrid.

## Installing Integrated Tools

PadoGrid automatically integrates its workspaces with JupyterLab and VS Code to provide an all-in-one environment where the client-side and server-side become one. The are not required to run bundles but highly recommended. You can install them following the links below.

- [JupyterLab](https://github.com/padogrid/padogrid/wiki/JupyterLab)

- [VS Code](https://github.com/padogrid/padogrid/wiki/VS-Code)

---

**[◀️ KryoSerializer Generator](KryoSerializer-Generator) :link: [Platform: VM ▶️](Platform-VM)**
