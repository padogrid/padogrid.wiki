**[◀️  Upgrading PadoGrid](Upgrading-PadoGrid) :link: [Migratng Workspaces ▶️](Migrating-Workspaces)**

---

## Bundle Installation Steps

Installing a PadoGrid bundle takes the following steps.

✏️  *You can skip the first two steps if you use the [PadoGrid Docker container](https://github.com/padogrid#running-padogrid-using-docker-and-podman), which has all the PadoGrid essentials already installed.*

1. Install `curl`, Maven, `git`, `jq`, JDK. See [Prerequisites](Quick-Start#prerequisites) for details.
1. Install PadoGrid. See [Installing Padogrid](Installing-Padogrid) for instructions. Note that PadoGrid must run in a `bash` terminal.
1. Each bundle's `README.md` document includes the *Required Software* section that lists the required software to run the bundle. See [Installing and Updating Products](Installing-and-Updating-Products) for instructions.
1. Execute the `install_bundle` comand shown in the *Installing Bundle* section of the bundle's `README.md` document.

## `README.md` Example: [GemFire Multi-Cluster Grafana Demo](https://github.com/padogrid/bundle-gemfire-10-cluster-wan-app-grafana)

...

### Installing Bundle

```bash
install_bundle -init -checkout bundle-gemfire-10-cluster-wan-app-grafana
```

... 

### Required Software

Please see [Installing Bundles](https://github.com/padogrid/padogrid/wiki/Installing-Bundles) for instructions on how to install this bundle and the required software.

- PadoGrid 1.0.2+
- GemFire 10.1.0+
- GemFire Management Console 1.3+
- Grafana 12.x, 11.x, 10.x
- Prometheus 2.x (As tested on GemFire 10.1.1, GemFire Prometheus does not support Prometheus 3.x)
- Maven 3.x
- jq 1.x

---

**[◀️  Upgrading PadoGrid](Upgrading-PadoGrid) :link: [Migratng Workspaces ▶️](Migrating-Workspaces)**
