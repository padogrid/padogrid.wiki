**[◀️ Gitea Repos](Gitea-Repos) :link: [Understanding PadoGrid Pods ▶️](Understanding-Padogrid-Pods)**

---

The PadoGrid distribution includes addon jar files for the supported data grid products. These jar files are found in the respective product `lib` directory as follows:

```bash
cd $PADOGRID_HOME
tree -L 2 */lib
```

Output:

```console
geode/lib
└── geode-addon-core-0.9.25-SNAPSHOT.jar
hazelcast/lib
├── hazelcast-addon-common-0.9.25-SNAPSHOT.jar
├── v3
│   ├── hazelcast-addon-core-3-0.9.25-SNAPSHOT.jar
│   └── hazelcast-addon-jet-demo-3-0.9.25-SNAPSHOT.jar
├── v4
│   ├── hazelcast-addon-core-4-0.9.25-SNAPSHOT.jar
│   ├── hazelcast-addon-jet-core-4-0.9.25-SNAPSHOT.jar
│   └── hazelcast-addon-jet-demo-4-0.9.25-SNAPSHOT.jar
└── v5
    └── hazelcast-addon-core-5-0.9.25-SNAPSHOT.jar
kafka/lib
└── kafka-addon-core-0.9.25-SNAPSHOT.jar
mosquitto/lib
└── mqtt-addon-core-0.9.25-SNAPSHOT.jar
redis/lib
└── redisson-addon-core-0.9.25-SNAPSHOT.jar
snappydata/lib
└── snappydata-addon-core-0.9.25-SNAPSHOT.jar
```

To use the addon jar files in your apps, the following padogrid jar files are required.

```bash
cd $PADOGRID_HOME
tree -P padogrid* lib/
```

Output:

```console
lib/
├── padogrid-common-0.9.18.jar
└── padogrid-tools-0.9.18.jar
```

❗️ Note that if you are running client apps outside the workspaces and they depend on PadoGrid addon services, then you must explicitly include these jar files in the client's class path. This explicit class path setting is not necessary for the apps running inside the workspaces, however, since PadoGrid automatically includes the addon jar files in their class path.

---

**[◀️ Gitea Repos](Gitea-Repos) :link: [Understanding PadoGrid Pods ▶️](Understanding-Padogrid-Pods)**

