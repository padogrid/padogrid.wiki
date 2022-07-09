**[◀️  Home](https://github.com/padogrid/padogrid/wiki/) :link: [Quick Start ▶️](Quick-Start)**

The following steps show how to install and run PadoGrid with Hazelcast OSS in less than five (5) minutes.

---

## Install PadoGrid

1. Install PadoGrid and Hazelcast OSS

```bash
curl -fsSL https://raw.githubusercontent.com/padogrid/padogrid/develop/padogrid-deployment/src/main/resources/common/bin_sh/install_padogrid | /bin/bash -s -- -quiet -product hazelcast-oss
```

2. Initialize PadoGrid

```bash
. ~/Padogrid/workspaces/myrwe/initenv.sh -quiet
echo ". ~/Padogrid/workspaces/myrwe/initenv.sh -quiet" >> ~/.bashrc
```

---

## Run Hazelcast

To run Hazelcast, you need Java. 

1. Download and install Java. All the underlying data grid products require JDK 1.8+. It must be JDK, not JRE.

  - [Oracle JDK](https://www.oracle.com/java/technologies/javase-downloads.html)
  - [Oracle Reference JDK](https://jdk.java.net/)
  - [Azule OpenJDK](https://www.azul.com/downloads/)
  - [Adoptium OpenJDK](https://adoptium.net/)

2. Update `JAVA_HOME`

:pencil2: For macOS, the Java installation directory is `/Library/Java/JavaVirtualMachines/<jdk-version>/Contents/Home`, for example, `/Library/Java/JavaVirtualMachines/jdk1.8.0_311.jdk/Contents/Home`.

```bash
update_products -product java
```

3. Start the default Hazelcast cluster, `myhz`

```bash
# Start both Hazelcast cluster and management center
start_cluster -all

# View cluster and management center status in detail
show_cluster -long
```

4. Create and run the default app, `perf_test`

```bash
# Create default app, 'perf_test'
create_app

# Change directory to perf_test
cd_app perf_test/bin_sh

# Ingest Eligibility and Profile data into Hazelcast
./test_ingestion -run

# Read back the ingested data from Hazelcast
./read_cache eligibility
```

5. View Hazelcast Management Center

:pencil2: `show_cluster -long` executed in Step 3 displays the management center URL. 

  - http://localhost:8080/hazelcast-mancenter

6. Teardown

```bash
# Stop both cluster and management center

stop_cluster -all
```

---

## What's Next?

The best way to quickly get familiar with PadoGrid is to walk through a condensed [cheat sheet](PadoGrid-Cheat-Sheet) that breaks down all the commands. You can view the PadoGrid cheat sheet in a couple of ways.

```bash
# Man page
man padogrid

# Or usage with '-?'.
padogrid -?
```

:pencil2: You can use `man command` or `command -?` to view the usage of any Padogrid command.

---

**[◀️  Home](https://github.com/padogrid/padogrid/wiki/) :link: [Quick Start ▶️](Quick-Start)**
