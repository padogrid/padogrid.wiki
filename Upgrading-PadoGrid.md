**[◀️ Updating Products](Updating-Products) :link: [Migrating Workspaces ▶️](Migrating-Workspaces)**

---

To create a sandbox environment, PadoGrid configures each workspace independently with Java, PadoGrid, and data grid product paths. This allows you to selectively upgrade workspaces without disrupting others. This also means you would need to upgrade each workspace individually.

:pencil2: *The [Updating Products](Updating-Products) section provides additional details on how to change product versions of local clusters. This section includes details on VM clusters and Java.*

## Upgrading Workspaces

You can upgrade workspaces by changing the product paths in the workspace's `setenv.sh` file. For example, the following sets `GEODE_HOME`.

```bash
switch_workspace myws
vi setenv.sh
```

**Workspace `setenv.sh`:**

```bash
if [ "$IN_POD" != "true" ]; then
   export PADOGRID_HOME="/Users/dpark/Padogrid/snapshots/padogrid_0.9.7"
   export JAVA_HOME="/Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home"
   export GEODE_HOME="/Users/dpark/Padogrid/products/apache-geode-1.13.2"
fi
```

You can also use the `change_version` command to update the Java and PadoGrid versions as shown in the following examples.

```bash
# Change Java and PadoGrid paths in the 'myws' workspace
change_version -java /Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home \
               -path /Users/dpark/Padogrid/snapshots/padogrid_0.9.7 \
               -workspace myws

# Change PadoGrid path in all workspaces in the current RWE
# (Note that the '-all' option also changes RWE's setenv.sh)
change_version -all -path /Users/dpark/Padogrid/snapshots/padogrid_0.9.7
```

Upon changing paths, to make the changes to take effect, you need to switch to the workspace once.

```bash
# Set the changes
switch_workspace
```

## Upgrading RWEs

You can upgrade workspaces by changing the product paths in the RWE's`setenv.sh` file. The product paths set in the RWE's `setenv.sh` file are used as the default paths which may be applied when you create new workspaces. They are similarly configured as in the workspace's `setenv.sh` file. The following shows the default paths set in a typical RWE `setenv.sh` file.

```bash
switch_rwe myrwe
vi setenv.sh
```

**RWE `setenv.sh`:**

```bash
if [ "$IN_POD" != "true" ]; then
   export PADOGRID_HOME="/Users/dpark/Padogrid/snapshots/padogrid_0.9.7"
   #export PADO_HOME=""
   export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.8.0_261.jdk/Contents/Home"
   export COHERENCE_HOME="/Users/dpark/Padogrid/products/Oracle/coherence"
   export GEMFIRE_HOME="/Users/dpark/Padogrid/products/pivotal-gemfire-9.10.5"
   export GEODE_HOME="/Users/dpark/Padogrid/products/apache-geode-1.13.1"
   export HAZELCAST_HOME="/Users/dpark/Padogrid/products/hazelcast-enterprise-4.1.1"
   export JET_HOME="/Users/dpark/Padogrid/products/hazelcast-jet-enterprise-4.4"
   export SNAPPYDATA_HOME="/Users/dpark/Padogrid/products/snappydata-1.2.0-bin"
   export SPARK_HOME="/Users/dpark/Padogrid/products/spark-3.1.1-bin-hadoop3.2"
   export HADOOP_HOME="/home/dpark/Padogrid/products/hadoop-3.3.1"
   export PRODUCT_HOME="$GEODE_HOME"
fi
```

:exclamation: `PRODUCT_HOME` is interally used by PadoGrid when switching workspaces. It must be set to any of the product paths in the RWE's `setenv.sh` file for handling the initial context switch. The product path set to `PRODUCT_HOME` becomes the default product path for that RWE.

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
VM_PADOGRID_HOME="/home/dpark/Padogrid/products/padogrid_0.9.7"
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

**[◀️ Updating Products](Updating-Products) :link: [Migrating Workspaces ▶️](Migrating-Workspaces)**
