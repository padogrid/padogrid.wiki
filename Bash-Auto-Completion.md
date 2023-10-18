**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**

---

PadoGrid supports bash auto-completion. All the options can be auto-completed by typing the tab key twice, i.e., `<tab><tab>`. For example, the main command, `padogrid`, displays all the supported sub-commands as follows:

```bash
padogrid <tab><tab>
padogrid <tab><tab>
-?                  create_docker       list_pods           show_cluster        stop_jupyter
-product            create_group        list_rwes           show_group          stop_mc
-rwe                create_k8s          list_workspaces     show_jupyter        stop_member
-version            create_pod          make_cluster        show_log            stop_pod
add_cluster         create_rwe          open_jupyter        show_mc             stop_rwe
add_member          create_script       open_vscode         show_pod            stop_workspace
add_node            create_workspace    pwd_cluster         show_products       switch_cluster
build_pod           find_padogrid       pwd_group           show_rwe            switch_pod
cd_app              help_padogrid       pwd_pod             show_workspace      switch_rwe
cd_cluster          install_bundle      pwd_rwe             shutdown_cluster    switch_workspace
cd_docker           install_padogrid    pwd_workspace       shutdown_rwe        tools
cd_k8s              kill_cluster        remove_app          shutdown_workspace  uninstall_product
cd_pod              kill_group          remove_cluster      start_cluster       update_products
cd_rwe              kill_member         remove_docker       start_group         vm_copy
cd_workspace        kill_rwe            remove_group        start_jupyter       vm_deploy_bundle
change_version      kill_workspace      remove_k8s          start_mc            vm_deploy_padogrid
clean_cluster       list_apps           remove_member       start_member        vm_download
cp_sub              list_clusters       remove_node         start_pod           vm_exec
create_app          list_docker         remove_pod          start_workspace     vm_install
create_bundle       list_groups         remove_workspace    stop_cluster        vm_sync
create_cluster      list_k8s            show_bundle         stop_group          vm_test
```

:exclamation: There is a well-known bash auto-completion bug in macOS and RHEL that prepends a backslash if you hit the tab key followed by an environment variable. If this happens to you then a workaround is to add the following command in `.bashrc` or `.bash_profile`. *Note that this is a macOS and RHEL bash bug and is NOT contributed by PadoGrid.*

```bash
# Fixes bash auto-complete bug that prepends '\' to env variables
shopt -s direxpand
```

---

**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Viewing PadoGrid Summaries ▶️](Viewing-PadoGrid-Summaries)**

