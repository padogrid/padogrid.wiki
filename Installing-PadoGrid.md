**[◀️ PadoGrid Components](PadoGrid-Components) :link: [Root Workspaces Environments (RWEs) ▶️](Root-Workspaces-Environments-(RWEs))**

---

Upon successful build (see [Building PadoGrid](Building-padogrid)), the following distribution files will be generated.

```console
# The following distributions contain all the padogrid components.
padogrid-deployment/target/assembly/padogrid_<version>.tar.gz
padogrid-deployment/target/assembly/padogrid_<version>.zip

# The following distributions contain all the padogrid components plus
# external applications.
padogrid-deployment/target/assembly/padogrid-all_<version>.tar.gz
padogrid-deployment/target/assembly/padogrid-all_<version>.zip
```

Inflate one of the distribution files in your file system. For example,

```console
mkdir -p ~/Padogrid/products
tar -C ~/Padogrid/products/ -xzf padogrid_0.9.1-SNAPSHOT.tar.gz
cd ~/Padogrid/products
tree -L 1 padogrid_0.9.1-SNAPSHOT
```

**Output:**

```console
padogrid_0.9.1-SNAPSHOT
├── LICENSE
├── NOTICE
├── README.md
├── RELEASE_NOTES.txt
├── bin_sh
├── etc
├── geode
├── hazelcast
├── lib
└── pods
```

---

**[◀️ PadoGrid Components](PadoGrid-Components) :link: [Root Workspaces Environments (RWEs) ▶️](Root-Workspaces-Environments-(RWEs))**