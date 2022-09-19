**[◀️ Bash Auto Completion](Bash-Auto-Completion) :link: [Updating Products ▶️](Updating-Products)**

---

As you get familiar with PadoGrid, you will create more and more additional RWEs and workspaces. You can easily navigate through your accumulated environments with the `padogrid` and `show_*` commands.

```console
show_bundle
show_cluster
show_group
show_jupyter
show_log
show_mc
show_pod
show_products
show_rwe
show_workspace
```

## Viewing RWEs

The `padogrid` command displays a summary of all the RWEs and their constituents in a tree view.

```console
padogrid
```
Our example outputs the following:

```console
.______      ___       _______   ______     _______ .______       __   _______ ™
|   _  \    /   \     |       \ /  __  \   /  _____||   _  \     |  | |       \
|  |_)  |  /  ^  \    |  .--.  |  |  |  | |  |  __  |  |_)  |    |  | |  .--.  |
|   ___/  /  /_\  \   |  |  |  |  |  |  | |  | |_ | |      /     |  | |  |  |  |
|  |     /  _____  \  |  '--'  |  '--'  | |  |__| | |  |\  \----.|  | |  '--'  |
| _|    /__/     \__\ |_______/ \______/   \______| | _| '._____||__| |_______/
Copyright 2020 Netcrest Technologies, LLC. All rights reserved.
v0.9.7
Manual: https://github.com/padogrid/padogrid/wiki

Root Workspaces Environments (RWEs)
-----------------------------------
/home/dpark/Padogrid/workspaces
└── myrwe
    └── myws [imdg_3.12.6, padogrid_0.9.7]

Current Workspace
-----------------
           PRODUCT: hazelcast
   Product Version: 3.12.6
PADOGRID_WORKSPACE: /home/dpark/Padogrid/workspaces/myrwe/myws
           CLUSTER: myhz
      CLUSTER_TYPE: imdg
               POD: local
          POD_TYPE: local
```

## Viewing RWE Summary

The `show_rwe` command displays a summary of the current or specified RWE.

```console
show_rwe
```

**Output:**

```console
/home/dpark/Padogrid/workspaces/myrwe
└── myws [imdg_3.12.6, padogrid_0.9.7]
    └── clusters
        └── mycluster
```

## Viewing Workspace Summary

The `show_workspace` command displays a summary of the current or specified workspace.

```console
show_workspace
```

**Output:**

```console
Workspace:
   myws [imdg_3.12.6, padogrid_0.9.7]

RWE Directory:
   /home/dpark/Padogrid/workspaces/myrwe

Workspace Directory:
   /home/dpark/Padogrid/workspaces/myrwe/myws

Workspace Type:
   local

clusters
└── mycluster
```

---

**[◀️ Bash Auto Completion](Bash-Auto-Completion) :link: [Updating Products ▶️](Updating-Products)**
