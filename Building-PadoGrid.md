**[◀️ Bundle Catalogs](Bundle-Catalogs) :link: [Supported Data Grid Products and Downloads ▶️](Supported-Data-Grid-Products-and-Downloads)**

---

## Supported OS

- Linux
- macOS
- Windows with [Cygwin](https://cygwin.com/)
- [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

## Required Software

To build PadoGrid, the following software must be installed first.

- [JDK 1.8 - JDK 1.11](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [Maven 3.x](https://maven.apache.org/download.cgi)

## Building `padogrid`

By default, Coherence is excluded in the build due to the lack of public Maven repositories. To build the Coherence module, you must fist manually install the Coherence package in your local Maven repository as described in the following link.

[Coherence Library](https://github.com/padogrid/padogrid/blob/develop/coherence-addon-core/README.md)

Once you have installed the Coherence package in your local Maven repository, you can include the Coherence module in the build by specifying the `-coherence` option as shown below. The `-man` option generates man pages. Note that generating man pages may take a few minutes to complete.

```bash
./build_dist.sh -coherence -man
```

You can include all the options by specifying the `-all` option. The following command has the same effect as the above command.

```bash
./build_dist.sh -all
```

If you wan to exclude man pages and Coherence then run the `build_dist.sh` script without any options.

```bash
chmod 755 build_dist.sh
./build_dist.sh
```

To see the usage, specify the `-?` option.

```bash
./build_dist.sh -?
```

## Building `padogrid` using `mvn`

You can also execute `mvn` as follows but it will not include man pages.

**Exclude man pages and Coherence:**

```bash
mvn install
```

**Exclude man pages but include Coherence:**

```bash
mvn install -Pcoherence
```

## Building `padogrid-all`

The PadoGrid distribution includes external apps that must be built separately. Instead of building them individually, you can use the `build_all.sh` script to build all of the supported external apps. This script generates the `padogrid-all_<version>.targ.gz` file that includes all of the apps that are fully compiled and packaged along with man pages.

```bash
chmod 755 build_all.sh
./build_all.sh
```

To see the usage, specify the `-?` option.

```bash
./build_all.sh -?
```

## Building and Running on Windows - Cygwin

PadoGrid fully supports Cygwin. Make sure to include the `curl` command when installing Cygwin. Some of the commands and apps relying on `curl` to make REST API calls.

[Cygwin](https://cygwin.com/)

## Building External Apps

The `padogrid_<version>` distribution contains external apps which you must separately build before you can use them. The `padogrid-all_<version>`, on the other hand, contains fully built external apps. The external apps are identifiable if their `bin_sh` directory contains the `build_app` command. You can simply run `build_app` to build the external apps as shown below.

```bash
cd apps/desktop/bin_sh
./build_app
```

---

**[◀️ Bundle Catalogs](Bundle-Catalogs) :link: [Supported Data Grid Products and Downloads ▶️](Supported-Data-Grid-Products-and-Downloads)**
