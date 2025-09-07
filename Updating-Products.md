**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**

PadoGrid maintains RWE and workspace configuration information in the `setenv.sh` file located in their respective directory. The environement variables you set in the RWE `setenv.sh` file apply to all of its workspaces. In each workspace, you can ovrride any of the environment variables in their `setenv.sh` file.

## RWE `setenv.sh`

You can change or add product paths in RWE as follows.

```bash
cd_rwe
vi setenv.sh
```

The RWE `setenv.sh` has contents similar to the following. You can freely set the paths in this file. Note that the `IN_POD` and `PRODUCT_HOME` environment variables shown below are reserved. `IN_POD` indicates whether the clusters are running inside or outside of a pod (Vagrant). Hence, the home paths set in the `if` block below are for clusters running outside of pods, i.e., on your host OS.

❗️ *The`PRODUCT_HOME` environment variable must be set to one of the product home paths. It is used internally to identify the default product.*

```bash
if [ "$IN_POD" != "true" ]; then
   export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.8.0_311.jdk/Contents/Home"
   export REDIS_HOME="/Users/dpark/Padogrid/products/redis-7.0.2"
   export PADODESKTOP_HOME="/Users/dpark/Padogrid/products/pado-desktop_2.0.4-B1"
   export HAZELCAST_DESKTOP_HOME="/Users/dpark/Padogrid/products/hazelcast-desktop_0.1.12"
   export CONFLUENT_HOME="/Users/dpark/Padogrid/products/confluent-7.4.0"
   export MOSQUITTO_HOME="/Users/dpark/Padogrid/products/mosquitto-2.0.18"
   export PROMETHEUS_HOME="/Users/dpark/Padogrid/products/prometheus-2.47.2.darwin-amd64"
   export GRAFANA_HOME="/Users/dpark/Padogrid/products/grafana-10.2.0"
   export PADOGRID_HOME="/Users/dpark/Padogrid/products/padogrid_1.0.2"
   export PADO_HOME="/Users/dpark/Padogrid/products/pado_0.6.2"
   export GEMFIRE_HOME="/Users/dpark/Padogrid/products/pivotal-gemfire-9.10.15"
   export GEODE_HOME="/Users/dpark/Padogrid/products/apache-geode-1.14.4"
   export HAZELCAST_HOME="/Users/dpark/Padogrid/products/hazelcast-enterprise-5.5.0"
   export HAZELCAST_MC_HOME="/Users/dpark/Padogrid/products/hazelcast-management-center-5.7.1"
   export COHERENCE_HOME="/Users/dpark/Padogrid/products/Oracle/coherence"
   export SNAPPYDATA_HOME="/Users/dpark/Padogrid/products/snappydata-1.2.0-bin"
   export HADOOP_HOME="/Users/dpark/Padogrid/products/hadoop-3.3.3"
   export KAFKA_HOME="/Users/dpark/Padogrid/products/kafka_2.13-3.3.1"
   export SPARK_HOME="/Users/dpark/Padogrid/products/spark-3.3.0-bin-hadoop3-scala2.13"
   export PRODUCT_HOME="$HAZELCAST_HOME"
fi
```

## Workspace `setenv.sh`

To change product paths specific to your workspace, you would set them in the workspace `setenv.sh` file.

```bash
cd_workspace
vi setenv.sh
```

The workspace `setenv.sh` file has contents similar to the following. You can freely set the paths in this file. The following example downgrades Hazelcast from 5.3.6 (see above) to 5.2.3. All others are left unchanged to use the default values set in the RWE `setenv.sh` file.

```bash
if [ "$IN_POD" != "true" ]; then
   export GRAFANA_HOME="/Users/dpark/Padogrid/products/grafana-10.2.0"
   export PADOGRID_HOME="/Users/dpark/Padogrid/products/padogrid_1.0.2"
   #export PADO_HOME=""
   export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk-11.0.15.1.jdk/Contents/Home"
   export HAZELCAST_HOME="/Users/dpark/Padogrid/products/hazelcast-enterprise-5.3.6"
   export HAZELCAST_MC_HOME="$HAZELCAST_HOME/management-center"
   #export COHERENCE_HOME=""
   #export REDIS_HOME=""
   #export GEMFIRE_HOME=""
   #export GEODE_HOME=""
   #export SNAPPYDATA_HOME=""
   #export SPARK_HOME=""
   #export KAFKA_HOME=""
   #export CONFLUENT_HOME=""
   #export HADOOP_HOME=""
fi
```

## `update_padogrid` Command

The `update_padogrid` command allows you to change products without manually editing the `setenv.sh` files. This is an interactive command that lists products from which you can select the ones you want to apply to the current RWE, the current workspace, or all the workspaces in the current RWE.

```bash
update_padogrid
```

**Example Output:**

```console
Products Directoy:
   /Users/dpark/Padogrid/products

The following product versions are found in the products directory.
The current workspace versions are highlighted.

PadoGrid
   [0] (none)
   [1] 1.0.2
   [5] 1.0.1
   [7] 1.0.0
   ...
Enter a version to add [0]: 1
Selected: [1] 1.0.2

Enter Java home path. Leave blank to skip.
[/Library/Java/JavaVirtualMachines/jdk-11.0.15.1.jdk/Contents/Home]:

Pado
   [0] (none)
   [2] 0.6.3
   [4] 0.6.2
   [5] 0.6.1

Enter a version to add [0]:
Selected: [0] (none)

...

GemFire
   [0] (none)
   [1] 10.1.1
   [2] 10.1.0
   [3] 10.0.3
   [4] 10.0.2
   [5] 9.15.1
   [6] 9.10.16
   [7] 9.10.15
   [8] 9.10.13

Enter a version to add [0]: 1
Selected: [1] 10.1.1

GemFire Management Console
   [0] (none)
   [1] 1.3.0
Enter a version to add [0]:

...
```

You can also change a single product by specifying the `-product` option. For example, the following changes the Hazelcast OSS product version.

```bash
update_padogrid -product hazelcast-oss
```

Output:

```console
Products Directoy:
   /Users/dpark/Padogrid/products

The following product versions are found in the products directory.
The current workspace versions are highlighted.

Hazelcast OSS
   [0] (none)
   [1] 5.5.0-slim
   [2] 5.5.0
   [3] 5.4.0-slim
   [4] 5.4.0
   [5] 5.3.8
   [6] 5.3.7-slim
   [7] 5.3.6-slim
   [8] 5.3.6
   [9] 5.3.5-slim
   ...
Enter a version to add [0]:
```

Run the following to view the usage.

```bash
update_padogrid -?
```

**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**
