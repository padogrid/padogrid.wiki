**[◀️ Understanding Workspaces](Understanding-Workspaces) :link: [Running Clusters ▶️](Running-Clusters)**

---

Under each workspace, you can create one or more data grid clusters. A cluster is created by running the `create_cluster` command which by default adds two (2) members. You can add more members by using the `add_member` command.

You can set the default values for cluster and pod using environment variables in a login shell or in `<workspace-dir>/setenv.sh`. If the `-cluster` or `-pod` options are not specified then the PadoGrid commands default to these environment variables.

| Environment Variables     | Descriptions             | Default |
| ------------------------- | ------------------------ | ------- |
| PRODUCT                   | Product name. Valid values are `geode`, `hazelcast`, `snappydata`, `coherence`, and `spark`. | N/A |
| CLUSTER                   | Cluster name. If the `-cluster` is not specified then the PadoGrid commands default to this value. | Geode: `mygeode`, GemFire: `mygemfire`, Hazelcast IMDG: `myhz`, Hazelcast Jet: `myjet`, SnappyData: `mysnappy`, ComputeDB: `mysnappy`, Spark: `myspark` |
| POD                       | Pod name. If the `-pod` option is not specified then the PadoGrid commands default to this value. | local |

## Cluster `setenv.sh`

Setting cluster specific environment variables such as `JAVA_OPTS` is done by adding them in `<cluster-dir>/setenv.sh`, which is sourced in by all PadoGrid commands after the workspace `setenv.sh` is sourced in. This means you can override workspace-level cluster settings from this file.

```console
# Add or override cluster specific settings in the following file:
vi $PADOGRID_WORKSPACE/clusters/$CLUSTER/setenv.sh
```

### SnappyData `setenv.sh`

In addition to `JAVA_OPTS`, for SnappyData clusters, the following environment variables are available for overriding the default bootstrap options or including additional bootstrap options.

| Variable     | For      | Description                          |
| ------------ | -------- | ------------------------------------ |
| LOCATOR_OPTS | Locators | An argument list of locator options. |
| LEAD_OPTS    | Leaders  | An argument list of leader options.  |
| MEMBER_OPTS  | Servers  | An argument list of server (member) options. |

## Default Member Startup Classes

By default, PadoGrid runs each member using the same default product commands and server classes as shown below.

### Geode/GemFire

```
gfsh start locator $GFSH_OPTS $JAVA_OPTS
gfsh start server $GFSH_OPTS $JAVA_OPTS --classpath=$CLASSPATH
```

### Hazelcast IMDG 3.x

```bash
"$JAVA" -server $JAVA_OPTS com.hazelcast.core.server.StartServer
```

### Hazelcast IMDG 4.x

```bash
"$JAVA" -server $JAVA_OPTS com.hazelcast.core.server.HazelcastMemberStarter
```

### Hazelcast Jet 3.x

```bash
"$JAVA" -server $JAVA_OPTS com.hazelcast.jet.server.StartServer
```

### Hazelcast Jet 4.x

```bash
"$JAVA" -server $JAVA_OPTS com.hazelcast.jet.server.JetMemberStarter
```

### SnappyData 1.x

```bash
snappy locator start $SNAPPY_OPTS $JAVA_OPTS
snappy server start $SNAPPY_OPTS $JAVA_OPTS -classpath=$CLASSPATH
snappy leader start $SNAPPY_OPTS $JAVA_OPTS -classpath=$CLASSPATH
```

### Coherence 14.x

```bash
"$JAVA" -server -showversion $JAVA_OPTS com.tangosol.net.DefaultCacheServer
```

### Spark 2.x, 3.x

```bash
SPARK_WORKER_OPTS=... start-daemon.sh start ...
```

where 

`GFSH_OPTS`, `SNAPPY_OPTS` and `JAVA_OPTS`, and SPARK_WORKER_OPTS are collections of bootstrap options provided in the workspace and cluster `setenv.sh` files. Note that there are additional Spark specific environment variables not shown in the above example.

## Custom Member Startup Classes: `RUN_SCRIPT`

You can also use a custom class to start members by creating a script and setting the `RUN_SCRIPT` environment variable to the script's path in the `setenv.sh` file. You would normally place the script in the same cluster's `bin_sh/` directory where the `setenv.sh` is located. The custom script inherits all the PadoGrid environment variables.

- `JAVA` - Java executable
- `JAVA_OPTS` - Java options
- `CLASSPATH` - Java class paths

The script can use the above environment variables to start the application as shown in the example below. Note that the member automatically runs in the background.

```bash
#!/usr/bin/env bash

"$JAVA" -server $JAVA_OPTS com.newco.mycluster.MyServer
```

You would set the script path in the cluster `setenv.sh` file as follows:

```bash
# In setenv.sh
RUN_SCRIPT=$CLUSTER_DIR/bin_sh/your_script
```

---

**[◀️ Understanding Workspaces](Understanding-Workspaces) :link: [Running Clusters ▶️](Running-Clusters)**
