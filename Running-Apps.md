**[◀️ Running Clusters Independent of PadoGrid](Running-Clusters-Independent-of-PadoGrid) :link: [Understanding Bundles ▶️](Understanding-Bundles)**

---

Before you can run apps, you must first install them by executing the `create_app` command.

```console
create_app -app perf_test -name my_perf_test
```

The above example installs the `perf_test` app in the `my_perf_test` folder. You can change directory into that folder using the `cd_app` command and run the app using one of the scripts provided in the `bin_sh` directory.

```console
cd_app my_perf_test; cd bin_sh
./test_ingestion -run
```

Each app comes with `README.md` which provides detailed instructions. For some apps, you may need to build them before you can execute them. In that case, you will see the `bin_sh/build_app` command. Simply run that command and it will automatically download the necessary files and build the app environment for you. For example, the `deskop` app requires you to build as shown in the example below.

```console
# If you don't specify the -name option then the app folder is created
# using the app name.
create_app -app desktop
cd_app desktop

# View README.md for instructions
less README.md

# Build desktop
cd bin_sh
./build_app

# Run desktop
cd ../hazelcast-desktop_0.1.4/bin_sh
./desktop
```

---

**[◀️ Running Clusters Independent of PadoGrid](Running-Clusters-Independent-of-PadoGrid) :link: [Understanding Bundles ▶️](Understanding-Bundles)**
