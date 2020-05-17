**[◀️ Bundle Repo Guidelines](Bundle-Repo-Guidelines) :link: [PadoGrid Addon Jars ▶️](PadoGrid-Addon-Jars)**

---

To provide bundle catalogs that list your online bundles, follow the layout of the PadoGrid's [catalog-bundles](https://github.com/padogrid/catalog-bundles) repo.

- Create a repo named `catalog-bundles`.
- List each product's bundles in their `.md` file, which must begin with the product name followed by `-catalog.md` in lower case. For example, `geode-catalog.md` for Geode, `gemfire-catalog.md` for GemFire, `hazelcast-catalog.md` for Hazelcast IMDG, `jet-catalog.md` for Jet, `snappydata-catalog.md` for SnappyData, `computedb-catalog.md` for ComputeDB, and etc.
- You can also combine the related products into one file. For example, `geode-catalog.md` for both Geode and GemFire, `hazelcast-catalog.md` for both Hazelcast IMDG and Jet, `snappydata-catalog.md` for both SnappyData and ComputeDB, and etc.
- The catalog file layout can be a simple list with links to bundle documents or a list of diagrams with links to bundle documents. There are no file format requirements but it must include the `install_bundle` command for each bundle listed.

The following shows the PadoGrid's [catalog-bundles](https://github.com/padogrid/catalog-bundles) repo directory layout.

```console
catalog-bundles/
├── geode
│   └── images
├── geode-catalog.md
├── hazelcast
│   └── images
├── hazelcast-catalog.md
├── LICENSE
└── README.md
```

If you properly created the `catalog-bundles` of your own then the following `show_bundle` command will display your Geode catalog in the browser.

```console
show_bundle -user user1 -catalog -product geode
```

---

**[◀️ Bundle Repo Guidelines](Bundle-Repo-Guidelines) :link: [PadoGrid Addon Jars ▶️](PadoGrid-Addon-Jars)**