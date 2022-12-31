The PadoGrid cheat sheet is displayed by executing the following.

```bash
man padogrid
padogrid -?
```

Output:

```console
NAME
   padogrid - Execute the specified padogrid command

SYNOPSIS
   padogrid [-product|-rwe|-version] [padogrid_command command] [-?]

DESCRIPTION
   Executes the specified padogrid command. If no options are specified then it displays
   the entire RWEs in a tree view.

   Note that the product displayed in a workspace node is the default product configured
   for that workspace and does not necessarily represent the how the components in the
   workspace are configured. For example, a workspace may contain a cluster configured
   with the default product and yet another cluster with another product.

OPTIONS
   -rwe
             If specified, then displays only RWEs in tree view. To display a space sparated
             list of RWEs, run 'list_rwes' instead.

   -product
             If specified, then displays the current workspace product version.

   -version
             If specified, then displays the current workspace padogrid version.

   padogrid_command
             One of the PadoGrid commands listed below.

COMMANDS
add_cluster		create_rwe		make_cluster		show_cluster		stop_member
add_member		create_workspace	open_jupyter		show_group		stop_pod
add_node		find_padogrid		open_vscode		show_jupyter		stop_rwe
build_pod		help_padogrid		padogrid		show_log		stop_workspace
cd_app			install_bundle		pwd_cluster		show_pod		switch_cluster
cd_cluster		install_padogrid	pwd_group		show_products		switch_group
cd_docker		install_rwe		pwd_pod			show_rwe		switch_pod
cd_k8s			kill_cluster		pwd_rwe			show_workspace		switch_rwe
cd_pod			kill_group		pwd_workspace		shutdown_cluster	switch_workspace
cd_rwe			kill_member		remove_app		shutdown_rwe		uninstall_product
cd_workspace		kill_rwe		remove_cluster		shutdown_workspace	update_products
change_version		kill_workspace		remove_docker		start_cluster		vm_copy
clean_cluster		list_apps		remove_group		start_group		vm_deploy_bundle
create_app		list_clusters		remove_k8s		start_jupyter		vm_deploy_padogrid
create_bundle		list_docker		remove_member		start_member		vm_download
create_cluster		list_groups		remove_node		start_pod		vm_exec
create_docker		list_k8s		remove_pod		start_workspace		vm_install
create_group		list_pods		remove_workspace	stop_cluster		vm_show_products
create_k8s		list_rwes		setenv.sh		stop_group		vm_sync
create_pod		list_workspaces		show_bundle		stop_jupyter		vm_test

SUMMARY
   PadoGrid commands are bash scripts grouped and identifiable by prefixes and postfixes as shown
   below. Bash auto-completion is automatically enabled for all the supported products including
   some of the product native commands.

   Prefixes
      cp_ (Hazelcast CP Subsystem), t_ (tools), vm_ (VMs).

   Postfixes
      _app, _bundle, _cluster, _datanode, _docker, _group, _jupyter, _k8s, _leader, _locator, _master, _member,
      _namenode, _pod, _rwe, _vm, _vscode, _worker, _workspace.

   APP
      cd_app                     Change directory to the specified app in the current workspace
      create_app                 Create a new app by installing the specified app that is part of the
      list_apps                  List all the apps in the specified workspace
      remove_app                 Remove the specified app from the current workspace

   BUNDLE
      create_bundle              Create a bundle tar ball that includes the files that may have been modified or added
      install_bundle             Install the specified bundle file in the current workspace
      show_bundle                List online bundles or display bundle descriptions
      vm_deploy_bundle           Deploy the specified bundle file to the specified VMs in padogrid environment

   CLUSTER
      add_cluster                Add a new cluster to the specified group in the current workspace
      cd_cluster                 Change directory to the specified cluster in the current workspace
      clean_cluster              Clean (remove) log files of all stopped members in the specified cluster
      create_cluster             Create a new cluster in the current workspace
      kill_cluster               Kill all running members in the specified cluster
      list_clusters              List all the clusters in the specified workspace
      make_cluster               Make a new product cluster in the current workspace
      pwd_cluster                Display the name of the present (current) working cluster in the current workspace
      remove_cluster             Remove the specified cluster from the current workspace
      show_cluster               Display the status of the specified cluster in the current workspace
      shutdown_cluster           Gracefully shutdown all active Geode members in the specified cluster
      start_cluster              Start all inactive members in the specified cluster
      stop_cluster               Stop all running members in the current workspace
      switch_cluster

   DATANODE (Hadoop)
      add_datanode               Add a new member to the specified cluster in the current workspace
      kill_datanode              Kill the specified member in the current cluster
      remove_datanode            Remove the specified member from the specified cluster in the current padogrid workspace
      start_datanode             Start a Spark member (worker) in the specified cluster
      stop_datanode              Stop the specified member in the specified cluster

   DOCKER
      cd_docker                  Change directory to the specified padogrid Docker cluster directory in the current workspace
      create_docker              Create a Docker environment in the current workspace
      list_docker                List all the Docker clusters in the specified workspace
      remove_docker              Remove the specified Docker cluster from the current workspace

   GROUP
      create_group               Create and group multiple clusters
      kill_group                 Kill the specified group of clusters in the specified workspace
      list_groups                List all the defined groups in the specified workspace
      pwd_group                  Display the name of the present (current) working group in the current workspace
      remove_group               Remove the specified group of clusters in the specified workspace
      show_group                 Display the status of the specified group of clusters in the specified workspace
      start_group                Start the specified group of clusters in the specified workspace
      stop_group                 Stop the specified group of clusters in the specified workspace
      switch_group

   K8S
      cd_k8s                     Change directory to the specified padogrid Kubernetes cluster directory in the current workspace
      create_k8s                 Create a Kubernetes environment in the current workspace
      list_k8s                   List all the Kubernetes clusters in the specified workspace
      remove_k8s                 Remove the specified Kubernetes cluster from the current workspace

   LEADER (SnappyData/ComputeDB)
      add_leader                 Add a new SnappyData leader to the specified cluster in the current workspace
      kill_leader                Kill the specified leader in the current cluster
      start_leader               Start a SnappyData leader
      stop_leader                Stop the specified SnappyData leader in the specified cluster

   LOCATOR (Geode/GemFire/SnappyData/ComputeDB)
      add_locator                Add a new locator to the specified cluster in the current workspace
      kill_locator               Kill the specified locator in the current cluster
      remove_locator             Remove the specified locator from the specified cluster in the current workspace
      start_locator              Start a locator in the specified cluster
      stop_locator               Stop the specified locator in the specified cluster

   MASTER (Spark)
      add_master                 Add a new master to the specified cluster in the current workspace
      kill_master                Kill the specified master in the current cluster
      remove_master              Remove the specified master from the specified cluster in the current workspace
      start_master               Start a Spark master in the specified cluster
      stop_master                Stop the specified master in the specified cluster

   MEMBER
      add_member                 Add a new member to the specified cluster in the current workspace
      kill_member                Kill the specified member in the current cluster
      remove_member              Remove the specified member from the specified cluster in the current workspace
      start_member               Display member configuration information in the specified cluster
      stop_member                Stop the specified member in the specified cluster

   NAMENODE (Hadoop)
      add_namenode               Add a new namenode to the specified cluster in the current workspace
      kill_namenode              Kill the specified namenode in the current cluster
      remove_namenode            Remove the specified namenode from the specified cluster in the current padogrid workspace
      start_namenode             Start a Hadoop namenode in the specified cluster
      stop_namenode              Stop the specified namenode in the specified cluster

   POD
      add_node                   Add one or more nodes to the specified pod in the current workspace
      build_pod                  Build the specified pod in the current workspace
      cd_pod                     Change directory to the specified padogrid pod in the current workspace
      create_pod                 Create a new pod in the current workspace
      list_pods                  List all the pods in the current workspace
      pwd_pod                    Display the name of the present (current) working pod in the current workspace
      remove_node                Remove one or more nodes from the specified pod in the current workspace
      remove_pod                 Remove the specified pod in the current workspace
      show_pod                   Display the pod status in the current workspace
      start_pod                  Start the specified pod in the current workspace
      stop_pod                   Stop the specified pod in the current workspace
      switch_pod

   RWE
      cd_rwe                     Change directory to the specified root workspaces environment
      create_rwe                 Initialize a padogrid root workspaces environment (RWE)
      install_rwe                Install the specified bundles in the specified RWE
      kill_rwe                   Kill all workspaces in the specified RWE
      list_rwes                  List all the root workspaces environments initialized by 'create_rwe'
      pwd_rwe                    Display the name of the present (current) working RWE (Root Workspaces Environment)
      show_rwe                   Display all the workspaces in the current padogrid workspaces environment
      shutdown_rwe               Gracefully shutdown all active clusters in the specified RWE
      stop_rwe                   Stop all workspaces in the specified RWE
      switch_rwe

   VM
      vm_copy                    Copy the specified file or directory to the same path in the specified VMs in padogrid environment
      vm_deploy_bundle           Deploy the specified bundle file to the specified VMs in padogrid environment
      vm_deploy_padogrid         Deploy the padogrid distribution to VMs
      vm_download                Download all the log and relevant files from the VMs to the local file system
      vm_exec                    Execute the specified command in the specified VMs except this VM
      vm_install                 Install the specified product on the remote VMs
      vm_show_products           Display installed product versions in all VMs
      vm_sync                    Synchronize the rmote VMs with the local workspace
      vm_test                    Test the VM workspace configurations

   WORKER (Spark)
      add_worker                 Add a new member to the specified cluster in the current workspace
      kill_worker                Kill the specified member in the current cluster
      remove_worker              Remove the specified member from the specified cluster in the current workspace
      start_worker               Start a Spark member (worker) in the specified cluster
      stop_worker                Stop the specified member in the specified cluster

   WORKSPACE
      cd_workspace               Change directory to the specified workspace
      create_workspace           Create a padogrid workspace environment
      kill_workspace             Kill all running clusters in the specified workspace
      list_workspaces            List all the workspaces in the current or specified RWE
      pwd_workspace              Display the present (current) padogrid workspace information
      remove_workspace           Remove the specified workspace
      show_workspace             Display the specified padogrid workspace information
      shutdown_workspace         Gracefully shutdown all active clusters in the specified workspace
      start_workspace            Start all the clusters in the specified workspace
      stop_workspace             Stop all running clusters in the specified workspace
      switch_workspace

   TOOLS (Geode/GemFire)
      t_generate_avro_pdx        Generate PdxSerializable classes based on Avro schema files
      t_generate_avro_schemas    Generate AVRO schema files
      t_generate_kryo_serializer Generate KryoSerializer
      t_generate_wrappers        Generate classes that extend the classes found in the specified package
      t_revoke_all_missing_disk_stores
                                 Iteratively revoke all missing data stores
      t_show_all_suspect_node_pairs
                                 Find the specified suspect node from all log files
      t_show_all_unexpectedly_left_members
                                 Display unexpectedly left members in chronological order
      t_show_all_unexpectedly_shutdown_removal
                                 Find the members that unexpectedly shutdown for removal from the cluster
      t_show_cluster_views       Display cluster views in chronological order
      t_show_member_join_requests
                                 Display member join requests received by the locators in chronological order
      t_show_membership_service_failure
                                 Display membership service failure and restarted messages from locators
      t_show_missing_disk_stores Display missing disk stores
      t_show_offline_members     Display offline regions per member
      t_show_quorum_check        Display quorum check status if any
      t_show_recovery_steps      Display recovery steps for the specfied type
      t_show_stuck_threads       Find stuck threads
      t_show_suspect_node_pair   Find the specified suspect node pair from the log files
      t_show_type                Determine the network partition type

   TOOLS (Hazelcast)
      t_generate_avro_schemas    Generate AVRO schema files
      t_generate_kryo_serializer Generate KryoSerializer
      t_generate_wrappers        Generate classes that extend the classes found in the specified package

   TOOLS (Others)
      open_jupyter               Open the current RWE JupyterLab workspace
      show_jupyter               Display Jupyter Notebook server status
      start_jupyter              Start a Jupyter server
      stop_jupyter               Stop Jupyter Notebook
      open_vscode                Open the specified workspace in VSCode

   CP SUBSYSTEM (Hazelcast)
      cp_add_member              Add the specified member to the CP members list in the specified cluster
      cp_close_session           Forcibly close the specified session in the specified cluster
      cp_destroy_group           Forcibly destroy the specified CP group in the specified cluster
      cp_remove_member           Remove the specified member from the specified CP group in the specified cluster
      cp_restart                 Restarts the specified CP subsystem in the specified cluster
      cp_show_group              Display the active members in the CP group in the specified cluster
      cp_show_group_names        Display all CP group names in the specified cluster
      cp_show_members            Display all active CP members in the specified cluster in the specified cluster

   MISCELLANEOUS
      find_padogrid              Find the specified installation in all RWEs
      help_padogrid              Display PadoGrid help page
      install_padogrid           Install Padogrid and downloable products
      show_products              Display installed product versions
      uninstall_product          Uninstall the specified product version
      update_products            Iteratively add or update product versions in the current RWE
      vm_show_products           Display installed product versions in all VMs

(base) padomac:p-1 dpark$ padogrid -?

WORKSPACE
   /Users/dpark/Padogrid/workspaces/rwe-oracle/p-1

NAME
   padogrid - Execute the specified padogrid command

SYNOPSIS
   padogrid [-product|-rwe|-version] [padogrid_command command] [-?]

DESCRIPTION
   Executes the specified padogrid command. If no options are specified then it displays
   the entire RWEs in a tree view.

   Note that the product displayed in a workspace node is the default product configured
   for that workspace and does not necessarily represent the how the components in the
   workspace are configured. For example, a workspace may contain a cluster configured
   with the default product and yet another cluster with another product.

OPTIONS
   -rwe
             If specified, then displays only RWEs in tree view. To display a space sparated
             list of RWEs, run 'list_rwes' instead.

   -product
             If specified, then displays the current workspace product version.

   -version
             If specified, then displays the current workspace padogrid version.

   padogrid_command
             One of the PadoGrid commands listed below.

COMMANDS
add_cluster		install_padogrid	remove_cluster		start_pod
add_member		install_rwe		remove_docker		start_workspace
add_node		kill_cluster		remove_group		stop_cluster
build_pod		kill_group		remove_k8s		stop_group
cd_app			kill_member		remove_member		stop_jupyter
cd_cluster		kill_rwe		remove_node		stop_member
cd_docker		kill_workspace		remove_pod		stop_pod
cd_k8s			list_apps		remove_workspace	stop_rwe
cd_pod			list_clusters		setenv.sh		stop_workspace
cd_rwe			list_docker		show_bundle		switch_cluster
cd_workspace		list_groups		show_cluster		switch_group
change_version		list_k8s		show_group		switch_pod
clean_cluster		list_pods		show_jupyter		switch_rwe
create_app		list_rwes		show_log		switch_workspace
create_bundle		list_workspaces		show_pod		uninstall_product
create_cluster		make_cluster		show_products		update_products
create_docker		open_jupyter		show_rwe		vm_copy
create_group		open_vscode		show_workspace		vm_deploy_bundle
create_k8s		padogrid		shutdown_cluster	vm_deploy_padogrid
create_pod		pwd_cluster		shutdown_rwe		vm_download
create_rwe		pwd_group		shutdown_workspace	vm_exec
create_workspace	pwd_pod			start_cluster		vm_install
find_padogrid		pwd_rwe			start_group		vm_show_products
help_padogrid		pwd_workspace		start_jupyter		vm_sync
install_bundle		remove_app		start_member		vm_test

SUMMARY
   PadoGrid commands are bash scripts grouped and identifiable by prefixes and postfixes as shown
   below. Bash auto-completion is automatically enabled for all the supported products including
   some of the product native commands.

   Prefixes
      cp_ (Hazelcast CP Subsystem), t_ (tools), vm_ (VMs).

   Postfixes
      _app, _bundle, _cluster, _datanode, _docker, _group, _jupyter, _k8s, _leader, _locator, _master, _member,
      _namenode, _pod, _rwe, _vm, _vscode, _worker, _workspace.

   APP
      cd_app                     Change directory to the specified app in the current workspace
      create_app                 Create a new app by installing the specified app that is part of the
      list_apps                  List all the apps in the specified workspace
      remove_app                 Remove the specified app from the current workspace

   BUNDLE
      create_bundle              Create a bundle tar ball that includes the files that may have been modified or added
      install_bundle             Install the specified bundle file in the current workspace
      show_bundle                List online bundles or display bundle descriptions
      vm_deploy_bundle           Deploy the specified bundle file to the specified VMs in padogrid environment

   CLUSTER
      add_cluster                Add a new cluster to the specified group in the current workspace
      cd_cluster                 Change directory to the specified cluster in the current workspace
      clean_cluster              Clean (remove) log files of all stopped members in the specified cluster
      create_cluster             Create a new cluster in the current workspace
      kill_cluster               Kill all running members in the specified cluster
      list_clusters              List all the clusters in the specified workspace
      make_cluster               Make a new product cluster in the current workspace
      pwd_cluster                Display the name of the present (current) working cluster in the current workspace
      remove_cluster             Remove the specified cluster from the current workspace
      show_cluster               Display the status of the specified cluster in the current workspace
      shutdown_cluster           Gracefully shutdown all active Geode members in the specified cluster
      start_cluster              Start all inactive members in the specified cluster
      stop_cluster               Stop all running members in the current workspace
      switch_cluster

   DATANODE (Hadoop)
      add_datanode               Add a new member to the specified cluster in the current workspace
      kill_datanode              Kill the specified member in the current cluster
      remove_datanode            Remove the specified member from the specified cluster in the current padogrid workspace
      start_datanode             Start a Spark member (worker) in the specified cluster
      stop_datanode              Stop the specified member in the specified cluster

   DOCKER
      cd_docker                  Change directory to the specified padogrid Docker cluster directory in the current workspace
      create_docker              Create a Docker environment in the current workspace
      list_docker                List all the Docker clusters in the specified workspace
      remove_docker              Remove the specified Docker cluster from the current workspace

   GROUP
      create_group               Create and group multiple clusters
      kill_group                 Kill the specified group of clusters in the specified workspace
      list_groups                List all the defined groups in the specified workspace
      pwd_group                  Display the name of the present (current) working group in the current workspace
      remove_group               Remove the specified group of clusters in the specified workspace
      show_group                 Display the status of the specified group of clusters in the specified workspace
      start_group                Start the specified group of clusters in the specified workspace
      stop_group                 Stop the specified group of clusters in the specified workspace
      switch_group

   K8S
      cd_k8s                     Change directory to the specified padogrid Kubernetes cluster directory in the current workspace
      create_k8s                 Create a Kubernetes environment in the current workspace
      list_k8s                   List all the Kubernetes clusters in the specified workspace
      remove_k8s                 Remove the specified Kubernetes cluster from the current workspace

   LEADER (SnappyData/ComputeDB)
      add_leader                 Add a new SnappyData leader to the specified cluster in the current workspace
      kill_leader                Kill the specified leader in the current cluster
      start_leader               Start a SnappyData leader
      stop_leader                Stop the specified SnappyData leader in the specified cluster

   LOCATOR (Geode/GemFire/SnappyData/ComputeDB)
      add_locator                Add a new locator to the specified cluster in the current workspace
      kill_locator               Kill the specified locator in the current cluster
      remove_locator             Remove the specified locator from the specified cluster in the current workspace
      start_locator              Start a locator in the specified cluster
      stop_locator               Stop the specified locator in the specified cluster

   MASTER (Spark)
      add_master                 Add a new master to the specified cluster in the current workspace
      kill_master                Kill the specified master in the current cluster
      remove_master              Remove the specified master from the specified cluster in the current workspace
      start_master               Start a Spark master in the specified cluster
      stop_master                Stop the specified master in the specified cluster

   MEMBER
      add_member                 Add a new member to the specified cluster in the current workspace
      kill_member                Kill the specified member in the current cluster
      remove_member              Remove the specified member from the specified cluster in the current workspace
      start_member               Display member configuration information in the specified cluster
      stop_member                Stop the specified member in the specified cluster

   NAMENODE (Hadoop)
      add_namenode               Add a new namenode to the specified cluster in the current workspace
      kill_namenode              Kill the specified namenode in the current cluster
      remove_namenode            Remove the specified namenode from the specified cluster in the current padogrid workspace
      start_namenode             Start a Hadoop namenode in the specified cluster
      stop_namenode              Stop the specified namenode in the specified cluster

   POD
      add_node                   Add one or more nodes to the specified pod in the current workspace
      build_pod                  Build the specified pod in the current workspace
      cd_pod                     Change directory to the specified padogrid pod in the current workspace
      create_pod                 Create a new pod in the current workspace
      list_pods                  List all the pods in the current workspace
      pwd_pod                    Display the name of the present (current) working pod in the current workspace
      remove_node                Remove one or more nodes from the specified pod in the current workspace
      remove_pod                 Remove the specified pod in the current workspace
      show_pod                   Display the pod status in the current workspace
      start_pod                  Start the specified pod in the current workspace
      stop_pod                   Stop the specified pod in the current workspace
      switch_pod

   RWE
      cd_rwe                     Change directory to the specified root workspaces environment
      create_rwe                 Initialize a padogrid root workspaces environment (RWE)
      install_rwe                Install the specified bundles in the specified RWE
      kill_rwe                   Kill all workspaces in the specified RWE
      list_rwes                  List all the root workspaces environments initialized by 'create_rwe'
      pwd_rwe                    Display the name of the present (current) working RWE (Root Workspaces Environment)
      show_rwe                   Display all the workspaces in the current padogrid workspaces environment
      shutdown_rwe               Gracefully shutdown all active clusters in the specified RWE
      stop_rwe                   Stop all workspaces in the specified RWE
      switch_rwe

   VM
      vm_copy                    Copy the specified file or directory to the same path in the specified VMs in padogrid environment
      vm_deploy_bundle           Deploy the specified bundle file to the specified VMs in padogrid environment
      vm_deploy_padogrid         Deploy the padogrid distribution to VMs
      vm_download                Download all the log and relevant files from the VMs to the local file system
      vm_exec                    Execute the specified command in the specified VMs except this VM
      vm_install                 Install the specified product on the remote VMs
      vm_show_products           Display installed product versions in all VMs
      vm_sync                    Synchronize the rmote VMs with the local workspace
      vm_test                    Test the VM workspace configurations

   WORKER (Spark)
      add_worker                 Add a new member to the specified cluster in the current workspace
      kill_worker                Kill the specified member in the current cluster
      remove_worker              Remove the specified member from the specified cluster in the current workspace
      start_worker               Start a Spark member (worker) in the specified cluster
      stop_worker                Stop the specified member in the specified cluster

   WORKSPACE
      cd_workspace               Change directory to the specified workspace
      create_workspace           Create a padogrid workspace environment
      kill_workspace             Kill all running clusters in the specified workspace
      list_workspaces            List all the workspaces in the current or specified RWE
      pwd_workspace              Display the present (current) padogrid workspace information
      remove_workspace           Remove the specified workspace
      show_workspace             Display the specified padogrid workspace information
      shutdown_workspace         Gracefully shutdown all active clusters in the specified workspace
      start_workspace            Start all the clusters in the specified workspace
      stop_workspace             Stop all running clusters in the specified workspace
      switch_workspace

   TOOLS (Geode/GemFire)
      t_generate_avro_pdx        Generate PdxSerializable classes based on Avro schema files
      t_generate_avro_schemas    Generate AVRO schema files
      t_generate_kryo_serializer Generate KryoSerializer
      t_generate_wrappers        Generate classes that extend the classes found in the specified package
      t_revoke_all_missing_disk_stores
                                 Iteratively revoke all missing data stores
      t_show_all_suspect_node_pairs
                                 Find the specified suspect node from all log files
      t_show_all_unexpectedly_left_members
                                 Display unexpectedly left members in chronological order
      t_show_all_unexpectedly_shutdown_removal
                                 Find the members that unexpectedly shutdown for removal from the cluster
      t_show_cluster_views       Display cluster views in chronological order
      t_show_member_join_requests
                                 Display member join requests received by the locators in chronological order
      t_show_membership_service_failure
                                 Display membership service failure and restarted messages from locators
      t_show_missing_disk_stores Display missing disk stores
      t_show_offline_members     Display offline regions per member
      t_show_quorum_check        Display quorum check status if any
      t_show_recovery_steps      Display recovery steps for the specfied type
      t_show_stuck_threads       Find stuck threads
      t_show_suspect_node_pair   Find the specified suspect node pair from the log files
      t_show_type                Determine the network partition type

   TOOLS (Hazelcast)
      t_generate_avro_schemas    Generate AVRO schema files
      t_generate_kryo_serializer Generate KryoSerializer
      t_generate_wrappers        Generate classes that extend the classes found in the specified package

   TOOLS (Others)
      open_jupyter               Open the current RWE JupyterLab workspace
      show_jupyter               Display Jupyter Notebook server status
      start_jupyter              Start a Jupyter server
      stop_jupyter               Stop Jupyter Notebook
      open_vscode                Open the specified workspace in VSCode

   CP SUBSYSTEM (Hazelcast)
      cp_add_member              Add the specified member to the CP members list in the specified cluster
      cp_close_session           Forcibly close the specified session in the specified cluster
      cp_destroy_group           Forcibly destroy the specified CP group in the specified cluster
      cp_remove_member           Remove the specified member from the specified CP group in the specified cluster
      cp_restart                 Restarts the specified CP subsystem in the specified cluster
      cp_show_group              Display the active members in the CP group in the specified cluster
      cp_show_group_names        Display all CP group names in the specified cluster
      cp_show_members            Display all active CP members in the specified cluster in the specified cluster

   MISCELLANEOUS
      find_padogrid              Find the specified installation in all RWEs
      help_padogrid              Display PadoGrid help page
      install_padogrid           Install Padogrid and downloable products
      show_products              Display installed product versions
      uninstall_product          Uninstall the specified product version
      update_products            Iteratively add or update product versions in the current RWE
      vm_show_products           Display installed product versions in all VMs
```