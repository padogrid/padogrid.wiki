**[◀️ Home](Home) :link: [Introduction ▶️](Introduction)**

---

Before you install PadoGrid, make sure you have Java and Maven installed.

- [JDK 1.8 - JDK 1.11](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Maven 3.x+](https://maven.apache.org/download.cgi)

## Install PadoGrid

Download and run [`install_padogrid`](https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid).

```bash
curl -sO https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid
chmod 755 install_padogrid
./install_padogrid
```

To download GemFire and Coherence, you must first sign in before you can download them. They can be downloaded from the following links.

- [VMware GemFire](https://network.pivotal.io/products/pivotal-gemfire) - VMware GemFire
- [Oracle Coherence](https://www.oracle.com/middleware/technologies/coherence-downloads.html) - Enterprise distribution.

### GemFire

To install GemFire, simply untar it in the `~/Padogrid/products` directory as follows.

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/pivotal-gemfire-9.10.6.tgz
```

### Coherence

Coherence installation is a bit involved. Follow the installation steps provided in the following Coherence link:

[Installing Oracle Coherence for Java](https://docs.oracle.com/en/middleware/standalone/coherence/14.1.1.0/install/installing-oracle-coherence-java.html#GUID-1E5D2FA7-579E-49DB-A23E-E4F63AAE3F46)

For our example, we will assume you have installed Coherence in the following directory:

```console
~/Padogrid/products/Oracle/coherence
```

If you will be building Coherence apps using Maven, then you should also install the Coherence library files in the local Maven repository as described in the following link. Coherence is not available in public Maven repos.

[Installing Coherence Library to Local Maven Repo](https://github.com/padogrid/padogrid/tree/develop/coherence-addon-core)


## Initialize RWE

Source in the RWE `initenv.sh` file which initializes your RWE-wide environment variables. If you want to make this RWE directory default then add the following line in `~/.bashrc`, `~/.bash_profile`, etc.

```bash
. ~/Padogrid/workspaces/myrwe/initenv.sh -quiet
```

### Hazelcast Enterprise

If you are running Hazelcast Enterprise, then enter your Hazelcast enterprise license keys in the workspaces `.hazelcastenv.sh` file as shown below. Other products do not require license keys.

```bash
vi ~/Padogrid/workspaces/myrwe/.hazelcastenv.sh
switch_rwe myrwe
vi .hazelcastenv.sh
IMDG_LICENSE_KEY=***
JET_LICENSE_KEY=***
MC_LICENSE_KEY=***
```

## Directory Structure

If you installed all of the data grid products, you should have a directory structure similar to the following.

```console
tree -L 2 ~/Padogrid/
```
**Output:**

```console
~/Padogrid/
├── build
│   └── padogrid
├── products
│   ├── apache-geode-1.13.1
│   ├── hazelcast-4.2
│   ├── hazelcast-enterprise-4.2
│   ├── hazelcast-jet-4.4
│   ├── hazelcast-jet-enterprise-4.4
│   ├── Oracle/Middleware/Oracle_Home/coherence
│   ├── padogrid_0.9.5
│   ├── pivotal-gemfire-9.10.6
│   └── spark-3.1.1-bin-hadoop3.2
└── workspaces
    └── myrwe
```

## Start Cluster

You can start/stop any of the products using the same PadoGrid commands.

```console
# 1. The 'install_padogrid' command created the default workspace named 'myws' and
#    the cluster you specified, i.e., 'mygeode'.
switch_workspace myws
switch_cluster mygeode
start_cluster

# 2. Check cluster status and member log
show_cluster -long
show_log

# 3. Create (or install) the perf_test app. To install other apps, use the '-app' option.
#    To install the same app under different name, use the '-name' option.
create_app

# 4. Change directory to perf_test and run its scripts to ingest mock data.
cd_app perf_test; cd bin_sh
./test_ingestion -run
./test_tx -run
```

## Geode/GemFire

If you created a workspace for Geode or GemFire then the `show_cluster` command should display the Pulse URL as shown below. Enter the URL in the browser to monitor the cluster.

Pulse URL: [http://localhost:7070/pulse](http://localhost:7070/pulse)

## Hazelcast

To monitor Hazelcast clusters, you need to separately start the Hazelcast Management Center by running `start_mc`.

```console
# Start management center.
start_mc

# Check management status
show_mc
```

The `show_mc` command should display the Management Center URL shown below. Enter the URL in the browser to monitor the cluster.

Management Center URL: [http://localhost:8080/hazelcast-mancenter](http://localhost:8080/hazelcast-mancenter)

## SnappyData

If you created a workspace for SnappyData or ComputeDB then the `show_cluster` command should display the Dashboard URL as shown below. Enter the URL in the browser to monitor the cluster.

Dashboard: [http://localhost:5050/dashboard](http://localhost:5050/dashboard)

## Spark

If you created a workspace for Spark then the `show_cluster` command should display the Master Web UI URL as shown below. Enter the URL in the browser to monitor the cluster.

Master Web UI: [http://localhost:8080](http://localhost:8080)

## Coherence

Coherence does not provide a web console but provides a JVisualVM plug-in for monitoring Coherence cluster members. Please follow the instructions in the following link.

[Monitoring Coherence](Monitoring-Coherence)

## Tear Down

```console
# Tear down. Stop all members
stop_cluster -all

# For Hazelcast, stop management center
stop_mc
```

---

**[◀️ Home](Home) :link: [Introduction ▶️](Introduction)**
