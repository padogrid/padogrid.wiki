PadoGrid supports bash auto-completion. All the options can be auto-completed by typing the tab key twice, i.e., `<tab><tab>`. For example, the main command, `padogrid`, displays all the supported sub-commands as follows:

```console
padogrid <tab><tab>
-version            create_cluster      list_pods           show_cluster        stop_workspace
add_member          create_docker       list_roots          show_log            switch_cluster
add_node            create_k8s          list_workspaces     show_mc             switch_root
build_pod           create_pod          pwd_cluster         show_pod            switch_workspace
cd_app              create_script       pwd_root            show_workspace      vm_copy
cd_cluster          create_workspace    pwd_workspace       shutdown_cluster    vm_deploy_addon
cd_docker           init_hzaddon        remove_app          shutdown_workspace  vm_deploy_bundle
cd_k8s              install_bundle      remove_cluster      start_cluster       vm_download
cd_pod              kill_cluster        remove_docker       start_mc            vm_exec
cd_root             kill_member         remove_k8s          start_member        vm_install
cd_workspace        kill_workspace      remove_member       start_pod           vm_sync
clean_cluster       list_apps           remove_node         stop_cluster        vm_test
cp_sub              list_clusters       remove_pod          stop_mc
create_app          list_docker         remove_workspace    stop_member
create_bundle       list_k8s            show_bundle         stop_pod
```

:exclamation: There is a well-known bash auto-completion bug in MacOS that prepends a backslash if you hit the tab key followed by an environment variable. If this happens to you then a workaround is to add the following command in `.bashrc` or `.bash_profile`. *Note that this is a macOS bash bug and is NOT contributed by PadoGrid.*

```bash
# Fixes bash auto-complete bug that prepends '\' to env variables
shopt -s direxpand
```

---

**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Workspace Lifecycle Management ▶️](Workspace-Lifecycle-Management)**