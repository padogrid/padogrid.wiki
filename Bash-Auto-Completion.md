**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**

---

PadoGrid supports bash auto-completion. All the options can be auto-completed by typing the tab key twice, i.e., `<tab><tab>`. For example, the main command, `padogrid`, displays all the supported sub-commands as follows:

```bash
padogrid <tab><tab>
-product            create_group        list_pods           remove_workspace    stop_cluster
-rwe                create_k8s          list_rwes           show_bundle         stop_datanode
-version            create_pod          list_workspaces     show_cluster        stop_group
add_cluster         create_rwe          make_cluster        show_group          stop_jupyter
add_datanode        create_workspace    open_jupyter        show_jupyter        stop_member
add_member          find_padogrid       open_vscode         show_log            stop_namenode
add_namenode        help_padogrid       pwd_cluster         show_pod            stop_pod
add_node            install_bundle      pwd_group           show_products       stop_rwe
build_pod           install_padogrid    pwd_pod             show_rwe            stop_workspace
cd_app              kill_cluster        pwd_rwe             show_workspace      switch_cluster
cd_cluster          kill_datanode       pwd_workspace       shutdown_cluster    switch_pod
cd_docker           kill_group          remove_app          shutdown_rwe        switch_rwe
cd_k8s              kill_member         remove_cluster      shutdown_workspace  switch_workspace
cd_pod              kill_namenode       remove_datanode     start_cluster       update_products
cd_rwe              kill_rwe            remove_docker       start_datanode      vm_copy
cd_workspace        kill_workspace      remove_group        start_group         vm_deploy_bundle
change_version      list_apps           remove_k8s          start_jupyter       vm_deploy_padogrid
create_app          list_clusters       remove_member       start_member        vm_exec
create_bundle       list_docker         remove_namenode     start_namenode
create_cluster      list_groups         remove_node         start_pod
create_docker       list_k8s            remove_pod          start_workspace
```

:exclamation: There is a well-known bash auto-completion bug in macOS and RHEL that prepends a backslash if you hit the tab key followed by an environment variable. If this happens to you then a workaround is to add the following command in `.bashrc` or `.bash_profile`. *Note that this is a macOS and RHEL bash bug and is NOT contributed by PadoGrid.*

```bash
# Fixes bash auto-complete bug that prepends '\' to env variables
shopt -s direxpand
```

---

**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**

