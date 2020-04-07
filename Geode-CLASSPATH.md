The Geode/GemFire class path is defined in the following order:

```console
$CLASSPATH
$GEODE_ADDON_WORKSPACE/clusters/<cluster>/plugins/*
$GEODE_ADDON_WORKSPACE/clusters/<cluster>/lib/*
$GEODE_ADDON_WORKSPACE/plugins/*
$GEODE_ADDON_WORKSPACE/lib/*
$GEODE_ADDON_HOME/geode/plugins/*
$GEODE_ADDON_HOME/geode/lib/*
$GEODE_ADDON_HOME/plugins/*
$GEODE_ADDON_HOME/lib/*
$GEODE_HOME/lib/*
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

**[◀️ Understanding Vagrant Pods](Understanding-Vagrant-Pods) :link: [Geode Kubernetest ▶️](Geode-Kubernetes)**