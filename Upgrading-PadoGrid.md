**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [PadoGrid Pods ▶️](Padogrid-Pods)**

---

To create a sandbox environment, PadoGrid configures each workspace independently with Java, PadoGrid, and data grid product paths. This allows you to upgrade only select workspaces without disrupting others. This also means you would need to upgrade each workspace individually.

## Upgrading Workspaces

You can upgrade workspaces by changing the product paths in the workspace's `setenv.sh` file. For example, the following shows the installed product paths for a Geode workspace.

```bash
switch_workspace ws-geode
vi setenv.sh
```

**Workspace `setenv.sh`:**

```bash
if [ "$POD" == "" ] || [ "$POD" == "local" ]; then
   export PADOGRID_HOME="/home/dpark/PadoGrid/products/padogrid_0.9.6"
   export JAVA_HOME="/home/dpark/Padogrid/products/jdk1.8.0_212"
   export GEODE_HOME="/home/dpark/Padogrid/products/apache-geode-1.13.1"
   export PRODUCT_HOME="$GEODE_HOME"
fi
```

You can also use the `change_version` command to update the Java and PadoGrid versions as shown in the following examples.

```bash
# Change Java and PadoGrid paths in the 'myws' workspace
change_version -java java_home_path -path padogrid_home_path -workspace myworkspace

# Change PadoGrid path in all workspaces in the current RWE
# (Note that the '-all' option also changes RWE's setenv.sh)
change_version -path padogrid__home_path -all
```

Upon changing paths, to make the changes to take effect, you need to switch to the workspace once.

```bash
# Set the changes
switch_workspace
```

## Upgrading RWEs

You can upgrade workspaces by changing the product paths in the RWE's`setenv.sh` file. The product paths set in the RWE's `setenv.sh` file are used as the default paths which may be applied when you create new workspaces. They are similarly configured as in the workspace's `setenv.sh` file. The following shows the default paths set in an example RWE `setenv.sh` file.

```bash
switch_rwe myrwe
vi setenv.sh
```

**RWE `setenv.sh`:**

```bash
if [ "$POD" == "" ] || [ "$POD" == "local" ]; then
   export PADOGRID_HOME="/home/dpark/Padogrid/products/padogrid_0.9.6"
   export JAVA_HOME="/home/dpark/Padogrid/products/jdk1.8.0_212"
   export HAZELCAST_HOME="/home/dpark/Padogrid/products/hazelcast-enterprise-4.1.2"
   export JET_HOME="/home/dpark/Padogrid/products/hazelcast-jet-enterprise-4.5"
   export PRODUCT_HOME="$HAZELCAST_HOME"
fi
```

Note that this example also includes `JET_HOME`. For Hazelcast, you can set both `HAZELCAST_HOME` and `JET_HOME` in this file but only one of them can be set to `PRODUCT_HOME` as the default data grid product path. For other data grid products, only one environment variable is used.

## Upgrading VM Workspaces

Upgrading VM workspaces is similar to upgrading local workspaces. For example, the following shows a Hazelcast VM product paths in the workspace's `setenv.sh` file.

```bash
switch_workspace ws-hazelcast
vi setenv.sh
```

**Workspace setenv.sh:**

```bash
# VM JDK home directory path.
VM_JAVA_HOME="/home/dpark/Padogrid/products/jdk1.8.0_212"
# VM product home directory path.
VM_PRODUCT_HOME="/home/dpark/Padogrid/products/hazelcast-enterprise-4.1.2"
# VM Hazelcast home directory path.
VM_HAZELCAST_HOME="$VM_PRODUCT_HOME"
# VM Jet home directory path.
VM_JET_HOME=""
# VM hosts may have the padogrid home path different from the local path.
VM_PADOGRID_HOME="/home/dpark/Padogrid/products/padogrid_0.9.6"
```

Upon changing VM paths in the `setenv.sh` file, to make the changes in effect, you need to switch to the workspace once and execute the `vm_sync` command.

❗ `vm_sync`automatically converts the local VM settings to the remote VM settings. Do not execute `vm_copy` to copy the workspace's `setenv.sh` file to the VMs.

```bash
# Set the changes
switch_workspace
# Apply the changes in the VMs.
vm_sync
```

## Upgrading VM RWEs

To upgrade a VM RWE, you must first remove the RWE's `setenv.sh` file from all the VMs before executing the `vm_sync` command. This is because RWEs on VMs are independently managed. For example, you can login to a VM and switch into an RWE, and then create workspaces from there. The workspaces you created from the VM are not visible to the local RWE and they are completely isolated and managed from the VM. If we allow `vm_sync` to upgrade the RWE's `setenv.sh` file then it will disrupt these workspaces, and therefore, as a safety measure, PadoGrid does not auto-upgrade RWEs.

❗ Note that the RWE's `setenv.sh` file does not contain VM environment variables. PadoGrid uses the workspace's VM variables instead to configure the remote RWE, hence you must switch into the workspace, and not the RWE as shown in the example below. The `VM_PADOGRID_WORKSPACES_HOME` is set in the workspace's `setenv.sh`.

```bash
switch_workspace ws-hazelcast
vm_exec "rm $VM_PADOGRID_WORKSPACES_HOME/setenv.sh"
vm_sync
```

---

**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [PadoGrid Pods ▶️](Padogrid-Pods)**
