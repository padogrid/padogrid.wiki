**[◀️ Home](Home) :link: [Introduction ▶️](Introduction)**

---

Before you install PadoGrid, make sure you have Java, Maven, and at least *one* of the data grid products installed.

- [JDK 1.8 - JDK 1.11](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Maven 3.x+](https://maven.apache.org/download.cgi)
- [Apache Geode](https://geode.apache.org/releases/) - Apache open source
- [VMware GemFire](https://network.pivotal.io/products/pivotal-gemfire) - VMware GemFire
- [Hazelcast](https://hazelcast.org/download/) - Open source, non-enterprise distribution. License not required.
- [Hazelcast Enterprise](https://hazelcast.com/download/customer/) - Enterprise distribution. License required.
- [SnappyData](https://github.com/TIBCOSoftware/snappydata/releases) - SnappyData open source
- [Tibco ComputeDB](https://www.tibco.com/products/tibco-computedb) - Enterprise distribution. License required.
- [Spark](https://spark.apache.org/downloads.html) - Spark open source
- [Oracle Coherence](https://www.oracle.com/middleware/technologies/coherence-downloads.html) - Enterprise distribution.

For our example, we'll install all the software components in the `~/Padogrid` directory. 

## Install Data Grid Product(s)

Download one of the data grid products listed above by following the link and install it in the `~/Padogrid/products` directory. 

You can install them anywhere in the file system but for our example, let's install them in the `~/Padogrid/products` directory. We only need one of them installed but you may want to install all of them if you are planning to try out the tutorials and/or run the online bundles (See [Bundle Catalogs](Bundle-Catalogs).)

```console
mkdir -p ~/Padogrid/products
```

### GemFire

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/pivotal-gemfire-9.10.6.tgz
```

### Geode

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/apache-geode-1.13.1.tgz
```

### Hazelcast

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/hazelcast-4.2.tar.gz 
```

### Jet

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/hazelcast-jet-4.4.tar.gz
```

### SnappyData

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/snappydata-1.2.0-bin.tar.gz
```

### Spark

```console
tar -C ~/Padogrid/products -xzf ~/Downloads/spark-3.1.1-bin-hadoop3.2.tgz
```

### Coherence

Follow the installation steps provided in the following Coherence link:

[Installing Oracle Coherence for Java](https://docs.oracle.com/en/middleware/standalone/coherence/14.1.1.0/install/installing-oracle-coherence-java.html#GUID-1E5D2FA7-579E-49DB-A23E-E4F63AAE3F46)

For our example, we will assume you have installed Coherence in the following directory:

```console
~/Padogrid/products/Oracle/Middleware/Oracle_Home/coherence
```

You must now install the Coherence library files in the local Maven repository as described in the following link.

[Installing Coherence Library to Local Maven Repo](https://github.com/padogrid/padogrid/tree/develop/coherence-addon-core)

## Install PadoGrid

You can download or build a PadoGrid distribution file as described below. 

### Download PadoGrid

You can download a PadoGrid release from the following link:

[https://github.com/padogrid/padogrid/releases](https://github.com/padogrid/padogrid/releases)

To download from shell:

```console
curl -sL -o ~/Downloads/padogrid_0.9.5.tar.gz \
https://github.com/padogrid/padogrid/releases/download/padogrid_0.9.5/padogrid_0.9.5.tar.gz
```

### Optional: Build PadoGrid

Instead of downloading a binary distribution, you can build it yourself as follows.

```console
# 1. Build PadoGrid
mkdir -p ~/Padogrid/build
cd ~/Padogrid/build
git clone https://github.com/padogrid/padogrid.git
cd padogrid
git checkout padogrid_0.9.5
chmod 755 *.sh

# To exclude Coherence:
./build_dist.sh

# To include Coherance:
# (You must first install the Coherence package in your local Maven repository.)
./build_dist.sh -coherence

# To include Coherence and man pages:
# (Downloads are built with this command.)
./build_dist.sh -coherence -man
```

The build script creates a PadoGrid distribution tarball in the `padogrid-deployment/target/assembly` directory. Let's copy it to the `~/Downloads` directory.

```console
cp padogrid-deployment/target/assembly/padogrid_0.9.5.tar.gz ~/Downloads
```

For Coherence installation details, please see the following section.

[Building Padogrid](https://github.com/padogrid/padogrid/wiki/Building-padogrid#building-padogrid)

## Install PadoGrid

```console
# 2. Untar the padogrid distribution tarball.
mkdir -p ~/Padogrid/products
tar -C ~/Padogrid/products -xzf ~/Downloads/padogrid_0.9.5.tar.gz
```

## Initialize PadoGrid

```console
# 3. Initialize padogrid. 'create_rwe' is an interactive command that
#    prompts for the workspaces directory and required software installation
#    paths. Note that the '-path' option is specified for our demo to create
#    the RWE home path and the '-rwe' option to create the 'myrwe' root workspaces
#    environment (RWE) where all the workspaces you create for the data grid 
#    product you specified will be stored. We also specified the cluster name,
#   'mycluster', which will be our first cluster.
~/Padogrid/products/padogrid_0.9.5/bin_sh/create_rwe \
-path ~/Padogrid/workspaces -rwe myrwe -cluster mycluster

# 4. If you choosed Hazelcast Enterprise in the above step, then enter your Hazelcast
#    enterprise license keys in the workspaces .hazelcastenv.sh file generated by the above
#    step. If you choosed Geode or GemFire then you will see the '.geodeenv.sh' file but
#    they do not require keys.
vi ~/Padogrid/workspaces/myrwe/.hazelcastenv.sh
IMDG_LICENSE_KEY=***
JET_LICENSE_KEY=***
MC_LICENSE_KEY=***

# 5. Source in the RWE initenv.sh file which initializes your RWE-wide
#    environment variables. If you want to make this RWE directory default then
#    add the following line in ~/.bashrc, ~/.bash_profile, etc.
. ~/Padogrid/workspaces/myrwe/initenv.sh -quiet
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

```console
# 6. The 'create_rwe' command created the default workspace named 'myws' and
#    the cluster you specified, i.e., 'mycluster'.
switch_workspace myws
switch_cluster mycluster
start_cluster

# 7. Check cluster status and member log
show_cluster -long
show_log

# 8. Create (or install) the perf_test app. To install other apps, use the '-app' option.
#    To install the same app under different name, use the '-name' option.
create_app

# 9. Change directory to perf_test and run its scripts to ingest mock data.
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
