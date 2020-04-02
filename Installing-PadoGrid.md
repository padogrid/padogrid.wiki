Upon successful build (see [Building PadoGrid](Building-padogrid)), the following distribution files will be generated.

```console
# The following distributions contain all the padogrid components.
padogrid-deployment/target/assembly/padogrid_<version>.tar.gz
padogrid-deployment/target/assembly/padogrid_<version>.zip

# The folling distributions contain all the padogrid components plus
# external applications.
padogrid-deployment/target/assembly/padogrid-all_<version>.tar.gz
padogrid-deployment/target/assembly/padogrid-all_<version>.zip
```

Inflate one of the distribution files in your file system. For example,

```console
mkdir -p ~/padogrid/products
tar -C ~/padogrid/products/ -xzf padogrid_0.9.1-SNAPSHOT.tar.gz
cd ~/padogrid/products
tree -L 1 padogrid_0.9.1-SNAPSHOT
padogrid_0.9.1-SNAPSHOT
├── LICENSE
├── NOTICE
├── README.md
├── RELEASE_NOTES.txt
├── apps
├── bin_sh
├── clusters
├── etc
├── k8s
├── lib
├── plugins
└── pods
```

## Creating Root Workspaces Environment (RWE)

Once you have installed PadoGrid, your next step is to create an RWE by running the `create_root` command. An RWE is explained in detail the next section.

```console
~/padogrid/products/padogrid_0.9.1-SNAPSHOT/bin_sh/create_root
```

---

**[◀️ PadoGrid Components](PadoGrid-Components) :link: [Root-Workspaces Environments (RWEs) ▶️](Root-Workspaces-Environments-(RWEs))**