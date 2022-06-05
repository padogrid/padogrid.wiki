**[◀️  KryoSerializer Generator](KryoSerializer-Generator) :link: [Pado Overview ▶️](Pado-Overview)**

## Pado/Pado Lite

The Pado/Pado Lite  class path is defined in the following order:

```console
$CLASSPATH
$PADOGRID_WORKSPACE/clusters/<cluster>/plugins/*
$PADOGRID_WORKSPACE/clusters/<cluster>/lib/*
$PADOGRID_WORKSPACE/plugins/*
$PADOGRID_WORKSPACE/lib/*
$PADOGRID_HOME/geode/plugins/*
$PADOGRID_HOME/geode/lib/*
$PADOGRID_HOME/lib/*
$GEODE_HOME/lib/geode-dependencies.jar
$PADO_HOME/plugins/*
$PADO_HOME/lib/*
```

To see member startup details, run the `start_member -simulate` command, which does not run the member but simulates the startup sequence that includes displaying the order of `CLASSPATH`, Java options, and arguments.

```console
start_member -simulate
```

Note that `CLASSPATH` and `JAVA_OPTS` can be set in `setenv.sh` at each directory level to include additional paths or override any paths set in the subsequent directory levels. The `setenv.sh` files are located as follows:

```console
$PADOGRID_WORKSPACE/clusters/$CLUSTER/bin_sh/setenv.sh
$PADOGRID_WORKSPACE/setenv.sh
$PADOGRID_HOME/bin_sh/setenv.sh
```

---

**[◀️  KryoSerializer Generator](KryoSerializer-Generator) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH) :link: [Home ▶️](Home)**
