**[◀️ Managing-Workspaces](Managing-Workspaces) :link: [Understanding Clusters ▶️](Understanding-Clusters)**

Once you switched into a workspace, you are able to run all the PadoGrid features completely isolated from other workspaces and PadoGrid versions. All of your work is stored in the workspace directory. You can think of a workspace as a sandbox in which you can safely create clusters, apps, and bundles without affecting other workspaces. Workspaces typically have the following directory structure.

```console
myws
├── .addonenv.sh
├── apps
│   ├── README.md
│   ├── desktop
│   ├── grafana
│   └── perf_test
├── clusters
├── docker
├── initenv.sh
├── k8s
├── pods
└── setenv.sh
```

## Workspace Shell Files

Every workspace comes with the shell files described below. They contain environment variables that are specific to the workspace.

### `setenv.sh`

In `setenv.sh`, you can override or introduce new environment variables. This file is imported by all PadoGrid commands allowing you to set or override workspace-wide environment variables. The following environment variables are typically set in this file.

| Environment Variables | Descriptions |
| --------------------- | ------------ |
| PADOGRID_HOME         | PadoGrid home directory path. This path is automatically set when you create a workspace. You can change this to another PadoGrid installation as needed. |
| JAVA_HOME             | JDK home directory path. |
| GEODE_HOME            | Geode/GemFire home directory path. This variable is set if the workspace is created for Geode or GemFire. |
| HAZELCAST_HOME        | Hazelcast home directory path. This variable is set if the workspace is created for Hazelcast. |
| JET_HOME              | Jet home directory path. This variable is set if the workspace is created for Jet.|
| SNAPPYDATA_HOME       | SnappyData/ComputeDB home directory path. This variable is set if the workspace is created for SnappyData or ComputeDB.|
| COHERENCE_HOME        | Coherence home directory path. This variable is set if the workspace is created for Coherence. |
| SPARK_HOME            | Spark home directory path. This variable is set if the workspace is created for Spark. |
| CLUSTER               | The default cluster. If the '-cluster' option is not specified then the default cluster is assumed. |
| POD                   | The default pod. If the '-pod' option is not specified then the default pod is assumed. | |
| JAVA_OPTS             | Additional Java options for running cluster members. |
| CLASSPATH             | Additional class paths for running cluster members. |

### `initenv.sh`

This file imports `setenv.sh` to set the environment variables and enables bash command completion. The `switch_workspace` command sources in this file to set the workspace environment variables. **Do not modify this file.**

### `.addonenv.sh`

This hidden file sets the `PADOGRID_WORKSPACE` environment variable to the workspace directory path. This is the single most important environment variable for managing workspaces. You should never modify this file. **Do not modify this file.**

| Environment Variables     | Descriptions              |
| ------------------------- | ------------------------- |
| PADOGRID_WORKSPACE        | Workspace directory path. |
| CLUSTER_TYPE              | Cluster type is one of `geode`, `gemfire`, `imdg`, `jet`, `snappydata`, `coherence`, and `standalone`. |
| PRODUCT                   | Product name. i.e., `geode`, `hazelcast`, `snappydata`, `coherence`, or `spark`. |

---

**[◀️ Managing-Workspaces](Managing-Workspaces) :link: [Understanding Clusters ▶️](Understanding-Clusters)**
