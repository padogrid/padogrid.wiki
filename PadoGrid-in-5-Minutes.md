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

2. Update `JAVA_HOME`. For macOS, the Java installation directory is `/Library/Java/JavaVirtualMachines/<jdk-version>/Contents/Home`, for example, `/Library/Java/JavaVirtualMachines/jdk1.8.0_311.jdk/Contents/Home`.

```bash
update_products -product java
```

3. Start the default Hazelcast cluster, `myhz`

```bash
start_cluster
```

4. Create and run the default app, `perf_test`

```bash
create_app
cd_app perf_test/bin_sh
./test_ingestion -run
./read_cache eligibility
```

5. Teardown

```bash
stop_cluster
```

---

**[◀️  Home](https://github.com/padogrid/padogrid/wiki/) :link: [Quick Start ▶️](Quick-Start)**
