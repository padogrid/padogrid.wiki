**[◀️  Upgrading PadoGrid](Upgrading-PadoGrid) :link: [Migratng Workspaces ▶️](Migrating-Workspaces)**

---

## Bundle Installation Steps

Installing a PadoGrid bundle takes the following steps.

✏️  *You can skip the first two (2) steps if you have already installed PadoGrid. Alternatively, you can use the [PadoGrid Docker container](https://github.com/padogrid#running-padogrid-using-docker-and-podman), which has all the PadoGrid essentials already installed.*

1. Install `curl`, Maven, `git`, `jq`, JDK. See [PadoGrid Prerequisites](Quick-Start#prerequisites) for details.
1. Install PadoGrid. See [Installing Padogrid](Installing-Padogrid) for instructions. Note that PadoGrid must be run in a `bash` terminal.
1. Install the software listed in the *Required Software* section in the bundle's `README.md` document.
   1. For PadoGrid native products, see [Installing and Updating Products](Installing-and-Updating-Products) for instructions.
   1. For others, install them following their installation instructions.
1. Execute the `install_bundle` comand shown in the *Installing Bundle* section of the bundle's `README.md` document.
1. If the bundle is installed in its own workspace, then execute `switch_workspace` to set the current workspace to the bundle's workspace.

## Bundle Installation Example

This section describes the instalaltion steps for the bundle, [GemFire Multi-Cluster Grafana Demo](https://github.com/padogrid/bundle-gemfire-10-cluster-wan-app-grafana).

### Example `README.md`

...

#### Installing Bundle

```bash
install_bundle -init -checkout bundle-gemfire-10-cluster-wan-app-grafana
```

... 

#### Required Software

Please see [Installing Bundles](https://github.com/padogrid/padogrid/wiki/Installing-Bundles) for instructions on how to install this bundle and the required software.

- PadoGrid 1.0.2+
- GemFire 10.1.0+
- Grafana 12.x, 11.x, 10.x
- Prometheus 2.x (As tested on GemFire 10.1.1, GemFire Prometheus does not support Prometheus 3.x)
- Maven 3.x
- jq 1.x

### Example Installation Steps

✏️  *You can skip the first two (2) steps if you have already installed PadoGrid. Alternatively, you can use the [PadoGrid Docker container](https://github.com/padogrid#running-padogrid-using-docker-and-podman), which has all the PadoGrid essentials already installed.*

1. Install `curl`, Maven, `git`, `jq`, JDK. Follow the each product's installation instructions. See [PadoGrid Prerequisites](Quick-Start#prerequisites) for details.

2. Install PadoGrid.

   ```bash
   # Make sure your terminal is in bash
   bash

   # Download install_script
   curl -sO https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid

   # Make install_script executable
   chmod 755 install_padogrid

   # Run install_script
   ./install_padogrid

   # Remove install_padogrid
   rm ./install_padogrid

   # Initialize PadoGrid
   . ~/.bashrc
   ```

3. Install the *Required Software* in the bundle's `README.md` document.

   1. For PadoGrid native products, see [Installing and Updating Products](Installing-and-Updating-Products) for instructions.
  
      - GemFire
        - GemFire must be installed manually due to download sign-on requirements. See [Manually Installing Products](https://github.com/padogrid/padogrid/wiki/Installing-and-Updating-Bundles#manually-installing-products) for details.
        - Download a GemFire distribution from Broadcom and place it in `$PADOGRID_ENV_BASE_PATH/downloads/`
        - Inflate the distribution tar ball in `$PADOGRID_ENV_BASE_PATH/products/`
          ```bash
          tar -C $PADOGRID_ENV_BASE_PATH/products -xzf $PADOGRID_ENV_BASE_PATH/downloads/vmware-gemfire-10.1.1.tgz
          ```
        - Update workspace with GemFire
          ```bash
          update_padogrid -product gemfire
          ```

      - Grafana
        ```bash
        install_padogrid -product grafana-enterprise
        update_padogrid -product grafana
        ```

      - Prometheus
        ```bash
        install_padogrid -product prometheus
        update_padogrid -product prometheus
        ```

4. Execute the `install_bundle` comand shown in the *Installing Bundle* section of the bundle's `README.md` document.

   ```bash
   install_bundle -init -checkout bundle-gemfire-10-cluster-wan-app-grafana
   ```

5. If the bundle is installed in its own workspace, then execute `switch_workspace` to set the current workspace to the bundle's workspace.

   *In this example, the `install_bundle -checkout` option installs the bundle in its own default workspace, i.e., `bundle-gemfire-10-cluster-wan-app-grafana`. We can set the current workspace by executing the following.*

   ```bash
   switch_workspace bundle-gemfire-10-cluster-wan-app-grafana
   ```

---

**[◀️  Upgrading PadoGrid](Upgrading-PadoGrid) :link: [Migratng Workspaces ▶️](Migrating-Workspaces)**
