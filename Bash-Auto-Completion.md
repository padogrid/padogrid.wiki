PadoGrid supports bash auto-completion. All the options can be auto-completed by typing the tab key twice, i.e., `<tab><tab>`. For example, the main command, `padogrid`, displays all the supported sub-commands as follows:

```console
padogrid <tab><tab>
-product            create_bundle       list_docker         remove_workspace    stop_member
-version            create_cluster      list_k8s            show_bundle         stop_pod
add_member          create_docker       list_pods           show_cluster        stop_workspace
add_node            create_k8s          list_rwes           show_log            switch_cluster
build_pod           create_pod          list_workspaces     show_mc             switch_rwe
cd_app              create_rwe          pwd_cluster         show_pod            switch_workspace
cd_cluster          create_script       pwd_rwe             show_workspace      vm_copy
cd_docker           create_workspace    pwd_workspace       shutdown_cluster    vm_deploy_bundle
cd_k8s              init_hazelcast      remove_app          shutdown_workspace  vm_deploy_padogrid
cd_pod              install_bundle      remove_cluster      start_cluster       vm_download
cd_rwe              kill_cluster        remove_docker       start_mc            vm_exec
cd_workspace        kill_member         remove_k8s          start_member        vm_install
clean_cluster       kill_workspace      remove_member       start_pod           vm_sync
cp_sub              list_apps           remove_node         stop_cluster        vm_test
create_app          list_clusters       remove_pod          stop_mc
```

:exclamation: There is a well-known bash auto-completion bug in macOS that prepends a backslash if you hit the tab key followed by an environment variable. If this happens to you then a workaround is to add the following command in `.bashrc` or `.bash_profile`. *Note that this is a macOS bash bug and is NOT contributed by PadoGrid.*

```bash
# Fixes bash auto-complete bug that prepends '\' to env variables
shopt -s direxpand
```

---

**[◀️ Initializing PadoGrid](Initializing-PadoGrid) :link: [Vagrant Pods ▶️](Vagrant-Pods)**