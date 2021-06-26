**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**

---

PadoGrid supports bash auto-completion. All the options can be auto-completed by typing the tab key twice, i.e., `<tab><tab>`. For example, the main command, `padogrid`, displays all the supported sub-commands as follows:

```bash
padogrid <tab><tab>
-product            create_docker       list_workspaces     show_mc             stop_rwe
-rwe                create_k8s          make_cluster        show_pod            stop_workspace
-version            create_pod          open_jupyter        show_products       switch_cluster
add_member          create_rwe          pwd_cluster         show_rwe            switch_pod
add_node            create_script       pwd_pod             show_workspace      switch_rwe
build_pod           create_workspace    pwd_rwe             shutdown_cluster    switch_workspace
cd_app              find_padogrid       pwd_workspace       shutdown_rwe        tools
cd_cluster          install_bundle      remove_app          shutdown_workspace  update_products
cd_docker           install_padogrid    remove_cluster      start_cluster       vm_copy
cd_k8s              kill_cluster        remove_docker       start_jupyter       vm_deploy_bundle
cd_pod              kill_member         remove_k8s          start_mc            vm_deploy_padogrid
cd_rwe              kill_rwe            remove_member       start_member        vm_download
cd_workspace        kill_workspace      remove_node         start_pod           vm_exec
change_version      list_apps           remove_pod          start_workspace     vm_install
clean_cluster       list_clusters       remove_workspace    stop_cluster        vm_sync
cp_sub              list_docker         show_bundle         stop_jupyter        vm_test
create_app          list_k8s            show_cluster        stop_mc
create_bundle       list_pods           show_jupyter        stop_member
create_cluster      list_rwes           show_log            stop_pod
```

:exclamation: There is a well-known bash auto-completion bug in macOS and RHEL that prepends a backslash if you hit the tab key followed by an environment variable. If this happens to you then a workaround is to add the following command in `.bashrc` or `.bash_profile`. *Note that this is a macOS and RHEL bash bug and is NOT contributed by PadoGrid.*

```bash
# Fixes bash auto-complete bug that prepends '\' to env variables
shopt -s direxpand
```

---

**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**
