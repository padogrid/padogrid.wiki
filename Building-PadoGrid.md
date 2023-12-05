**[◀️ Bundle Catalogs](Bundle-Catalogs) :link: [Supported Data Grid Products and Downloads ▶️](Supported-Data-Grid-Products-and-Downloads)**

---

## Supported OS

- Linux
- macOS
- Windows with [Cygwin](https://cygwin.com/)
- [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

## Required Software

To build PadoGrid, the following software must be installed first.

- [JDK 1.8+](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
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

## Building and Running on Windows - Cygwin

PadoGrid fully supports [Cygwin](https://cygwin.com/). Make sure to include the `curl` command when installing Cygwin. Some of the commands and apps relying on `curl` to make REST API calls.

---

**[◀️ Bundle Catalogs](Bundle-Catalogs) :link: [Supported Data Grid Products and Downloads ▶️](Supported-Data-Grid-Products-and-Downloads)**
