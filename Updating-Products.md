**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**

PadoGrid maintains RWE and workspace configuration information in the `setenv.sh` file located in their respective directory. The environement variables you set in the RWE `setenv.sh` file apply to all of its workspaces. In each workspace, you can ovrride any of the environment variables in their `setenv.sh` file.

## RWE `setenv.sh`

You can change or add product paths in RWE as follows.

```bash
cd_rwe
vi setenv.sh
```

The RWE `setenv.sh` has contents similar to the following. You can freely set the paths in this file. Note that the `IN_POD` and `PRODUCT_HOME` environment variables shown below are reserved. `IN_POD` indicates whether the clusters are running inside or outside of a pod (Vagrant). Hence, the home paths set in the `if` block below are for clusters running outside of pods, i.e., on your host OS.

:exclamation: *The`PRODUCT_HOME` environment variable must be set to one of the product home paths. It is used internally to identify the default product.*

```bash
if [ "$IN_POD" != "true" ]; then
   export PADOGRID_HOME="/home/dpark/Padogrid/products/padogrid_0.9.7"
   export PADO_HOME=""
   export JAVA_HOME="/etc/alternatives/java_sdk_1.8.0"
   export COHERENCE_HOME=""
   export GEMFIRE_HOME=""
   export GEODE_HOME="/home/dpark/Padogrid/products/apache-geode-1.13.2"
   export HAZELCAST_HOME="/home/dpark/Padogrid/products/hazelcast-4.2"
   export HAZELCAST_MC_HOME="/home/dpark/Padogrid/products/hazelcast-management-center-4.2021.04"
   export JET_HOME="/home/dpark/Padogrid/products/hazelcast-jet-4.5-slim"
   export JET_MC_HOME=""
   export SNAPPYDATA_HOME=""
   export SPARK_HOME="/home/dpark/Padogrid/products/spark-3.1.2"
   export HADOOP_HOME="/home/dpark/Padogrid/products/hadoop-3.3.1"
   export PRODUCT_HOME="$HAZELCAST_HOME"
fi
```

## Workspace `setenv.sh`

To change product paths specific to your workspace, you would set them in the workspace `setenv.sh` file.

```bash
cd_workspace
vi setenv.sh
```

The workspace `setenv.sh` file has contents similar to the following. You can freely set the paths in this file. The following example downgrades Hazelcast from 4.2 (see above) to 4.1.2. All others are left unchanged to use the default values set in the RWE `setenv.sh` file.

```bash
if [ "$IN_POD" != "true" ]; then
  #export PADOGRID_HOME=
  #export PADO_HOME=
  #export JAVA_HOME=
  export HAZELCAST_HOME="/home/dpark/Padogrid/products/hazelcast-4.1.2"
  export HAZELCAST_MC_HOME="$HAZELCAST_HOME/management-center"
  #export JET_HOME=""
  #export JET_MC_HOME=""
  #export COHERENCE_HOME=""
  #export GEMFIRE_HOME=""
  #export GEODE_HOME=""
  #export SNAPPYDATA_HOME=""
  #export SPARK_HOME=""
  #export HADOOP_HOME=""
fi
```

## `update_products` Command

The `update_products` command allows you to change products without manually editing the `setenv.sh` files. This is an interactive command that lists products from which you can select the ones you want to apply to the current RWE, the current workspace, or all the workspaces in the current RWE.

:pencil2: *The `install_padogrid` and `update_products` commands exclude Java, which must be installed separately. To upgrade Java, you can use the [`change_version`](Upgrading-Padogrid) command instead.*

```bash
update_products
```

**Example Output:**

```console
Products Directoy:
   /Users/dpark/Padogrid/products

The following product versions are found in the products directory.
The current workspace versions are highlighted.

PadoGrid
   [0] (none)
   [1] 0.9.7
   [2] 0.9.6
   [3] 0.9.5
   [4] 0.9.4
Enter a version to add [0]: 1
Selected: [1] 0.9.7

Pado
   [0] (none)
Enter a version to add [0]:
Selected: [0] (none)

GemFire
   [0] (none)
   [1] 9.10.5
   [2] 9.10.4
   [3] 9.10.2
Enter a version to add [0]: 1
Selected: [1] 9.10.5

Geode
   [0] (none)
   [1] 1.13.2
   [2] 1.13.1
   [3] 1.13.0
   [4] 1.12.0
Enter a version to add [0]:

...
```

You can also change a single product by specifying the `-product` option. For example, the following changes the Hazelcast OSS product version.

```bash
update_products -product hazelcast-oss
```

Output:

```console
Products Directoy:
   /Users/dpark/Padogrid/products

The following product versions are found in the products directory.
The current workspace versions are highlighted.

Hazelcast OSS
   [0] (none)
   [1] 4.2.1
   [2] 4.2
   [3] 4.1.2
   [4] 4.1
   [5] 4.0.3
   [6] 4.0.2
   [7] 3.8.1
   [8] 3.8
Enter a version to add [0]:
```

Run the following to view the usage.

```bash
update_products -?
```

**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**
