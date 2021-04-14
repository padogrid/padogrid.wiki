**[◀️ Gitea Repos](Gitea-Repos) :link: [Understanding PadoGrid Pods ▶️](Understanding-Padogrid-Pods)**

---

The PadoGrid distribution includes addon jar files for the supported data grid products. These jar files are found in the respective product `lib` directory as follows:

```console
ls geode/lib/geode-addon-*.jar
ls hazelcast/lib/v?/hazelcast-common-*.jar
ls hazelcast/lib/v?/hazelcast-addon-*.jar
ls snappydata/lib/snappydata-addon-*.jar
ls coherence/lib/coherence-addon-*.jar
```

❗️ Note that if you are running client apps outside the workspaces and they depend on PadoGrid addon services, then you must explicitly include these jar files in the client's class path. This explicit class path setting is not necessary for the apps running inside the workspaces, however, since PadoGrid automatically includes the addon jar files in their class path.

---

**[◀️ Gitea Repos](Gitea-Repos) :link: [Understanding PadoGrid Pods ▶️](Understanding-Padogrid-Pods)**
