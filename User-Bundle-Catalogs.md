**[◀️ Bundle Repo Guidelines](Bundle-Repo-Guidelines) :link: [Private Bundle Repos ▶️](Private-Bundle-Repos)**

---

To provide bundle catalogs that list your online bundles, follow the layout of the PadoGrid's [catalog-bundles](https://github.com/padogrid/catalog-bundles) repo.

- Create a repo named `catalog-bundles`.
- List each product's bundles in their `.md` file, which must begin with the product name followed by `-catalog.md` in lower case. For example, `geode-catalog.md` for Geode, `gemfire-catalog.md` for GemFire, `hazelcast-catalog.md` for Hazelcast IMDG, `jet-catalog.md` for Jet, `snappydata-catalog.md` for SnappyData, `computedb-catalog.md` for ComputeDB, and etc.
- You can also combine the related products into one file. For example, `geode-catalog.md` for both Geode and GemFire, `hazelcast-catalog.md` for both Hazelcast IMDG and Jet, `snappydata-catalog.md` for both SnappyData and ComputeDB, and etc.
- The `all-catalog.md` file combines all of the products. This file is shown when the `show_bundle -all -catalog` is executed.
- The catalog file layout can be a simple list with links to bundle documents or a list of diagrams with links to bundle documents. There are no file format requirements but it must include the `install_bundle` command for each bundle listed.

The following shows the PadoGrid's [catalog-bundles](https://github.com/padogrid/catalog-bundles) repo directory layout.

```console
catalog-bundles/
├── all-catalog.md
├── geode
│   └── images
├── geode-catalog.md
├── hazelcast
│   └── images
├── hazelcast-catalog.md
├── LICENSE
├── README.md
├── snappydata
│   └── images
└── snappydata-catalog.md
```

This repo includes scripts that auto-generate the catalog files by scanning the repos maintained by the catalog repo's user account. To generate all catalogs, run `update_all_catalogs`. You can also generate individual product catalog by running `update_catalog`.

```bash
# Generate all catalogs
./update_all_catalogs

# Generate Geode catalog only
./update_catalog -product geode
```

If you have properly created the `catalog-bundles` of your own then the following `show_bundle` command will display your Geode catalog in the browser.

```console
show_bundle -user user1 -catalog -product geode
```

---

**[◀️ Bundle Repo Guidelines](Bundle-Repo-Guidelines) :link: [Private Bundle Repos ▶️](Private-Bundle-Repos)**
