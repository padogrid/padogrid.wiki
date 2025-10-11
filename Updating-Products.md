**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**

To install the Padogrid supported products, you can use `install_padogrid` for manually inflate the product distributions in the directory, `$PADOGRID_ENV_BASE_PATH/products/`.

- `install_padogrid`
- `$PADOGRID_ENV_BASE_PATH/products`

To use the the installed products, a workspace must be updated with their versions by executing `update_padogrid` or manually updating the RWE and/or workspace `setenv.sh` files.

- `update_padogrid`
- RWE `setenv.sh`
- Workspace `setenv.sh`

## Installing Products

### `install_padogrid` Command

The interactive command, `install_padogrid`, allows you to download and install one or more products based on their versions. By default, it prompts for installtion of each supported product.

```bash
install_padogrid
```

**Example Output:**

```console
This command installs the following downlodable products:

[0]  PadoGrid                    https://github.com/padogrid/padogrid/releases
[1]  Apache Geode                https://archive.apache.org/dist/geode/
[2]  Hazelcast Enterprise        https://hazelcast.jfrog.io/artifactory/download/hazelcast-enterprise
[3]  Hazelcst OSS                https://hazelcast.com/open-source-projects/downloads/archives
[4]  Hazelcast Management Center https://hazelcast.com/open-source-projects/downloads/archives/
[5]  HazelcastDesktop            https://github.com/netcrest/hazelcast-desktop/releases
[8]  REDIS OSS                   https://github.com/redis/redis/releases
[9]  TIBCO SnappyData            https://github.com/TIBCOSoftware/snappydata/releases
[10] Apache Spark                https://archive.apache.org/dist/spark/
[11] Apache Kafka                https://archive.apache.org/dist/kafka/
[12] Kafka Confluent Platform    https://packages.confluent.io/archive/
[13] Apache Hadoop               https://archive.apache.org/dist/hadoop/common/
[14] Prometheus                  https://github.com/prometheus/prometheus/releases
[15] Grafana Enterprise/OSS      https://grafana.com/grafana/download?edition=enterprise&pg=get&plcmt=selfmanaged-box1-cta1
[16] Apache  Derby               https://archive.apache.org/dist/db/derby/
[17] Eclipse Mosquitto           https://mosquitto.org/files/source/

The following products are not included in this command due to their download sign-in requirements.
To install them, you must download them manually. Make sure to install them in the PadoGrid
products directory. See the PadoGrid manual for instructions.

[1] Oracle Coherence     https://www.oracle.com/middleware/technologies/coherence-downloads.html
[2] Redis Enterprise     https://redis.com/redis-enterprise-software/download-center/software/
[3] Redis Stack          https://redis.io/download/
[4] TIBCO ComputeDB      https://edelivery.tibco.com/storefront/index.ep
[5] VMware Tanzu GemFire https://network.pivotal.io/products/pivotal-gemfire

Note that this command does not install Java. It expects that you have already installed JDK 1.8+ and
prompts for the JAVA_HOME path. If you haven't installed it, then you can download it from one of the
following sites.

[0] Oracle JDK       https://www.oracle.com/java/technologies/javase-downloads.html
[1] Oracle OpenJDK   https://jdk.java.net/
[2] Azule OpenJDK    https://www.azul.com/downloads/
[3] Adoptium OpenJDK https://adoptium.net/
Enter the PadoGrid environment base directory path. All of the products will be installed in this directory.
[/Users/dpark/Padogrid]:


PadoGrid environment base directory: /Users/dpark/Padogrid

PadoGrid https://github.com/padogrid/padogrid/releases
   [1] 1.0.3
   [1] 1.0.2 [installed]
   [2] 1.0.1 [installed]
   [3] 1.0.0
   ...
Enter a version to install or leave blank to skip: 24
PadoGrid Selected: 1.0.3

...

Hazelcast Enterprise https://hazelcast.jfrog.io/artifactory/download/hazelcast-enterprise
   [0] 5.5.6-slim
   [1] 5.5.6
   [2] 5.5.5-slim [installed]
   [3] 5.5.5 [installed]
   [4] 5.5.4-slim
   [5] 5.5.4
   [6] 5.5.2-slim
   ...
Enter a version to install or leave blank to skip:
...
```

If you want to install a single product then you can specify the option, `-product <product_name>`. The following interactively installs Kafka.

```bash
install_padogrid -product kafka
```

You can also specify the version number of the product you want to install. The following non-interactively installs Kafka version 2.13-3.9.1.

```bash
install_padogrid -product kafaka -version 3.9.1
```

Run the following to view the usage.

```bash
install_padogrid -?
```

### Manually Installing Products

If you do not have access to the Internet from your Padogrid environment or for those products that must be downloaded manually such as GemFire due to their sign-on requirements, you can manually install them in the following directory.

```bash
$PADOGRID_ENV_BASE_PATH/products/
```

**Example:**

The following comand inflates a GemFire distribution tar ball in the `$PADOGRID_ENV_BASE_PATH/products/` dirctory. Note that following the PadoGrid conventions, although it is not required, the GemFire distribution tar ball is downloaded in the `$PADOGRID_ENV_BASE_PATH/downloads/` directory in this example.

```bash
tar -C $PADOGRID_ENV_BASE_PATH/products/ -xzf $PADOGRID_ENV_BASE_PATH/downloads/vmware-gemfire-10.1.1.tgz
```

## Updating Products

### `update_padogrid` Command

To use the installed products, you must update your workspace by running the interactive command, `update_padogrid`. This command lists the installed products from which you can interactively select the ones you want to apply to the current RWE, the current workspace, or all the workspaces in the current RWE.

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
   [2] 1.0.1
Enter a version to add [0]: 1
Selected: [1] 1.0.2

Enter Java home path. Leave blank to skip.
[/Library/Java/JavaVirtualMachines/jdk-11.0.15.1.jdk/Contents/Home]:

Pado
   [0] (none)
   [1] 0.6.3
   [2] 0.6.2
   [3] 0.6.1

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

You can also specify the version number of the product you want to update. The following non-interactively updates the current workspace with Kafka version 2.13-3.9.1.

```bash
update_padogrid -product kafaka -version 2.13-3.9.1
```

Run the following to view the usage.

```bash
update_padogrid -?
```

### Manually Updating Products

PadoGrid maintains RWE and workspace configuration information in the `setenv.sh` file located in their respective directory. The environement variables you set in the RWE `setenv.sh` file apply to all of its workspaces. In each workspace, you can ovrride any of the environment variables in their respective `setenv.sh` file.

#### RWE `setenv.sh`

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
   export KAFKA_HOME="/Users/dpark/Padogrid/products/kafka_2.13-3.9.1"
   export SPARK_HOME="/Users/dpark/Padogrid/products/spark-3.3.0-bin-hadoop3-scala2.13"
   export PRODUCT_HOME="$HAZELCAST_HOME"
fi
```

#### Workspace `setenv.sh`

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

#### Refreshing Workspace

❗️**IMPORTANT:** *Once you have updated your workspace with different versions of products, to make the changes effective, you must execute the `switch_workspace` command.*

```bash
switch_worspace
```

**[◀️ Viewing PadoGrid Summaries](Viewing-PadoGrid-Summaries) :link: [Upgrading PadoGrid ▶️](Upgrading-PadoGrid)**
