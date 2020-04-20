**[◀️ Understanding-Vagrant-Pods](Understanding-Vagrant-Pods) :link: [Creating Jet Workspace ▶️](Creating-Jet-Workspace)**

---

The Hazelcast class path is defined in the following order:

```console
$CLASSPATH
$PADOGRID_WORKSPACE/clusters/<cluster>/plugins/*
$PADOGRID_WORKSPACE/clusters/<cluster>/lib/*
$PADOGRID_WORKSPACE/plugins/*
$PADOGRID_WORKSPACE/lib/*
$PADOGRID_HOME/hazelcast/plugins/v?/*
$PADOGRID_HOME/hazelcast/lib/v?/*
$PADOGRID_HOME/plugins/*
$PADOGRID_HOME/lib/*
$HAZELCAST_HOME/lib/hazelcast-enterprise-all-<version>.jar
$HAZELCAST_HOME/user-lib/*
```

To see member startup details, run the `start_member -simulate` command, which does not run the member but simulates the startup sequence that includes displaying the order of `CLASSPATH`, Java options, and arguments.

```console
start_member -simulate
```

Note that `CLASSPATH` can be set in `setenv.sh` at each directory level to include additional paths or override any paths set in the subsequent directory levels. The `setenv.sh` files are located as follows:

```console
$PADOGRID_WORKSPACE/clusters/$CLUSTER/bin_sh/setenv.sh
$PADOGRID_WORKSPACE/setenv.sh
$PADOGRID_HOME/bin_sh/setenv.sh
```

---

**[◀️ Understanding-Vagrant-Pods](Understanding-Vagrant-Pods) :link: [Creating Jet Workspace ▶️](Creating-Jet-Workspace)**