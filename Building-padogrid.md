## Supported OS

- Linux
- macOS
- Windows with [Cygwin](https://cygwin.com/)
- [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

## Required Software

To build PadoGrid, the following software must be installed first.

- [JDK 1.8 - JDK 1.11](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Maven](https://maven.apache.org/download.cgi)

## Building `padogrid`
If you want to generate man pages then execute `build_dist`.sh. **This is the recommended way to build PadoGrid.**

```console
chmod 755 build_dist.sh
./build_dist.sh
```

## Building `padogrid-all`

You can also execute `mvn` as follows but it will not include man pages.

```console
mvn install
```

The PadoGrid distribution includes external apps that must be built separately. Instead of building them individually, you can use the `build_all.sh` script to build all of the supported external apps. This script generates the `padogrid-all_<version>.targ.gz` file that includes all of the apps that are fully compiled and packaged along with man pages.

```console
chmod 755 build_all.sh
./build_all.sh
```

## Building and Running on Windows - Cygwin

PadoGrid fully supports Cygwin. Make sure to include the `curl` command when installing Cygwin if you want to run the [Grafana app](https://github.com/padogrid/padogrid/padogrid-deployment/src/main/resources/hazelcast/apps/grafana).

[Cygwin: https://cygwin.com/](https://cygwin.com/)