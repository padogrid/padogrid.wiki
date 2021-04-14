**[◀️ Understanding Clusters](Understanding-Clusters) :link: [Running Clusters Independent of PadoGrid ▶️](Running-Clusters-Independent-of-PadoGrid)**

---

Let's experiment some of the PadoGrid commands in the `myws` workspace we created earlier in our example. Please note that all the commands apply to all the supported data grid products.

1. Create a new cluster. When you created a workspace, you also created the default cluster such as `mygeode`,  `mygemfire`, `myhz`, `myjet`, `mysnappy`, or `myspark`. Instead of using the default cluster, let's create a new cluster named `finance`.

```console
create_cluster -cluster finance
```

:key: If you have not entered the license key when you created the workspace with Hazelcast Enterprise or Jet Enterprise distribution then the above command displays the following message.

```console
WORKSPACE
   /home/dpark/workspaces/wsl-hazelcast/myws

LICENSE KEY WARNING:
-----------------------------------------------------------------------------------
It seems you have not entered the enterprise license key. You can enter it in any
of the following files. The higher in the list the wider it is applied. For example,
setting it in '/home/dpark/workspaces/wsl-hazelcast/setenv.sh', applies to all workspaces
in that directory.

   /home/dpark/products/padogrid_0.9.5/setenv.sh
   /home/dpark/workspaces/myrwe/myws/setenv.sh
   /home/dpark/workspaces/myrwe/myws/clusters/finance/bin_sh/setenv.sh

The recommended file to place your license key(s) is the following file. This allows
all workspaces to inherit the license key(s).

/home/dpark/workspaces/myrwe/myws/setenv.sh

-----------------------------------------------------------------------------------
LICENSE KEY WARNING:
It seems you have not entered the enterprise license key. You can enter it in any
of the following files. The higher in the list the wider it is applied. For example,
setting it in '.hazecastenv.sh', applies to all workspaces in that directory.

   /Users/dpark/workspace/myrwe/.hazelcastenv.sh
   /home/dpark/workspaces/myrwe/myws/setenv.sh
   /home/dpark/workspaces/myrwe/myws/clusters/finance/bin_sh/setenv.sh

The following is the recommended file to place your license key(s). This allows
all workspaces to inherit the license key(s).

/Users/dpark/workspace/myrwe/.hazelcastenv.sh
-----------------------------------------------------------------------------------
```

:key: If you see the above message, then you should enter your license key in one of the listed files. You won't be able to run the cluster without a valid license key. This message appears only if you have Hazelcast Enterprise or Jet Enterprise installed.

2. By default, the `create_cluster` command adds two (2) members. If you want a member to the cluster then execute the `add_member` command. Let's add three (3) more members.

```console
add_member -cluster finance
add_member -cluster finance
add_member -cluster finance
```

3. The above command adds three (3) additional members making the cluster size of five (5) members. The `show_cluster` command will display each member's status.

```console
show_cluster -cluster finance
```

4. If you are tired of typing the `-cluster` option then you can switch clusters.

```console
switch_cluster finance
```

5. With the `switch_cluster` command executed, if you execute any commands without the `-cluster` option, then they will only apply to the `finance` cluster. Try the `show_cluster` command, for example.

```console
show_cluster
```

6. The `create_cluster` command generates the `cluster.properties` file in the cluster's `etc` directory. You can edit this file to configure member specific properties such as the heap min and max sizes.

```console
# First, change directory to the finance cluster directory
cd_cluster
cat etc/cluster.properties
```

7. Similarly, `create_cluster` places the default data grid configuration file in the `etc` directory. You can edit it or replace it with your configuration file.

```console
# Geode/GemFire
cat etc/gemfire.properties
cat etc/cache.xml

# Hazelcast/Jet
cat etc/hazelcast.xml
cat etc/hazelcast-jet.xml

# SnappyData/ComputeDB
cat etc/gemfire.properties

# Coherence
cat etc/cache-config.xml
cat tangosol-coherence-override.xml
```

8. If you have application jar files that need to be in the cluster (member) class path, then place them in the any of the `plugins` directory. See the [CLASSPATH](CLASSPATH) section for the class path order.

```console
# View plugins directories
cd_cluster; ls plugins
cd_workspace; ls plugins

# The above commands can also be executed as follows
ls $PADOGRID_WORKSPACE/clusters/$CLUSTER/plugins/
ls $PADOGRID_WORKSPACE/plugins/
```

9. Once you are satisfied with the cluster configuration, you can now start the cluster using the `start_cluster` command.

```console
start_cluster
```

10. You can execute the `show_cluster` command to see the cluster status. Let's supply the `-long` option to see details.

```console
show_cluster -long
```

11. To view member log files, run the `show_log` command.

```console
# "tail -f" the first member log (-num 1)
show_log

# "tail -f" the second member log
show_log -num 2

# "less" the first meber log
show_log -full
```

12. If you are running Hazelcast then you can also start the Management Center by running the `start_mc` command.

```console
# For Hazelcast IMDG and Jet only
start_mc
```

13. You can execute the `show_cluster -long` command to see the detailed cluster status including the Geode/GemFire Pulse or Hazelcast Management Center URL.

```console
show_cluster -long
```

14. You can stop the cluster by executing the `stop_cluster` command.

```console
# To stop members only
stop_cluster

# To stop members, leaders and locators (Geode/GemFire, SnappyData/ComputeDB only)
stop_cluster -all
```

15. Similarly, you can stop the Hazelcast Management Center by executing the `stop_mc` command.

```console
stop_mc
```

---

**[◀️ Understanding Clusters](Understanding-Clusters) :link: [Running Clusters Independent of PadoGrid ▶️](Running-Clusters-Independent-of-PadoGrid)**
