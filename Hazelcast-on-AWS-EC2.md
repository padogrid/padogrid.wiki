**[◀️ Hazelcast Workspaces on VMs](Hazelcast-Workspaces-on-VMs) :link: [Reactivating Hazelcast Workspaces on AWS EC2 ▶️](Reactivating-Hazelcast-Workspaces-on-AWS-EC2)**

---

# Hazelcast/Jet on AWS EC2 Instances

This article provides step-by-step instructions for creating and running a `hazelcast-addon` workspace on AWS EC2 instances.

## Launch EC2 Instances

From the EC2 Dashboard launch five (5) EC2 instances of type `t2.micro` on three (3) different availability zones and collect their public IP addresses. For our example, we launched two (2) instances on each of the `us-east-2a` and `us-east-2b` availability zones, one (1) instance on `us-east-2c` for the management center, named the instances, and collected their public IP addresses as follows:

| Name       | IP Address     | Availability Zone | Tag                 |
| ---------- | -------------- | ----------------- | ------------------- |
| mancenter  | 3.19.14.241    | us-east-2c        | hzaddon/aws-cluster |   
| member1    | 3.135.241.115  | us-east-2a        | hzaddon/aws-cluster |
| member2    | 52.14.100.181  | us-east-2a        | hzaddon/aws-cluster |
| member3    | 3.135.226.150  | us-east-2b        | hzaddon/aws-cluster |
| member4    | 18.216.40.10   | us-east-2b        | hzaddon/aws-cluster |

We also created the key-value tag of `hzaddon` and `aws-cluster` which we will use when we configure the EC2 discovery service later.

### Security Group

For our example, the security group for the EC2 instances should have the following rules defined for both inbound and outbound traffics.

| Type             | Protocol | Port Range | Source           | Description  |
| -------------- | -------- | ---------- | ---------------- | ------------ |
| HTTP           | TCP      | 80         | Custom 0.0.0.0/0 | HTTP required by AWS discovery service |
| HTTP           | TCP      | 80         | Custom ::/0      | HTTP required by AWS discovery service |
| Custom TCP Rule| TCP      | 8080       | Custom 0.0.0.0/0 | Management Center |
| Custom TCP Rule| TCP      | 8080       | Custom ::/0      | Management Center |
| SSH            | TCP      | 22         | Custom 0.0.0.0/0 | SSH |
| SSH            | TCP      | 22         | Custom ::/0      | SSH |
| HTTPS          | TCP      | 443        | Custom 0.0.0.0/0 | HTTPS required by AWS discovery service |
| HTTPS          | TCP      | 443        | Custom ::/0      | HTTPS required by AWS discovery service |
| Custom TCP Rule| TCP      | 5701       | Custom 0.0.0.0/0 | Hazelcast Member |
| Custom TCP Rule| TCP      | 5701       | Custom ::/0      | Hazelcast Member |
## Create VM Workspace

To create a workspace, run `create_workspace`, which by default runs in the interactive mode. For our example, let's run it in the non-interactive mode by specifying the `-quiet` option as shown below. (Change the option values to your settings.)

```console
create_workspace -quiet \
-name ws-aws-hazelcast \
-cluster myhz \
-java /Library/Java/JavaVirtualMachines/jdk1.8.0_261.jdk/Contents/Home \
-product /Users/dpark/Padogrid/products/hazelcast-enterprise-4.1.1 \
-vm 3.19.14.241,3.135.241.115,52.14.100.181,3.135.226.150,18.216.40.10 \
-vm-java /home/ec2-user/Hazelcast/jdk1.8.0_271 \
-vm-product /home/ec2-user/Hazelcast/hazelcast-enterprise-4.1.1 \
-vm-padogrid /home/ec2-user/Hazelcast/padogrid_0.9.4-SNAPSHOT \
-vm-workspaces /home/ec2-user/Hazelcast/workspaces \
-vm-user ec2-user \
-vm-key /Users/dpark/Work/aws/dpark.pem
```

The above creates the workspace named `ws-aws-hazelcast` and places all the installations in the `/home/ec2-user/Hazelcast` directory. When you are done with installation later, each EC2 instance will have the following folder contents:

```console
/home/ec2-user/Hazelcast
├── hazelcast-enterprise-4.1.1
├── hazelcast-addon_0.9.4-SNAPSHOT
├── jdk1.8.0_271
└── workspaces
    ├── initenv.sh
    ├── setenv.sh
    └── ws-aws-hazelcast
        └── clusters
            └── myhz
```

The non-vm options, `-java` and `-product` must be set to Java and Hazelcast home paths in your local file system.

The following table shows the breakdown of the options.

| Option         | Value                                                   | Description                     |
|--------------- | ------------------------------------------------------- | ------------------------------- |
| -name          | ws-aws-hazelcast                                        | Workspace name                  |
| -cluster       | myhz                                                    | Cluster name                    |
| -java          | /Library/Java/JavaVirtualMachines/jdk1.8.0_261.jdk/Contents/Home | JAVA_HOME, local file system |
| -product       | /Users/dpark/Padogrid/products/hazelcast-enterprise-4.1.1 | HAZELCAST_HOME, local file system   |
| -vm            | 3.18.113.154,3.21.44.203,18.218.42.247, 18.222.225.117,18.188.216.237 | EC2 instance public IP addresses. Must be separated by comma with no spaces |
| -vm-java       | /home/ec2-user/Hazelcast/jdk1.8.0_271                   | JAVA_HOME, EC2 instances        |
| -vm-product    | /home/ec2-user/Hazelcast/hazelcast-enterprise-4.1.1     | HAZELCAST_HOME, EC2 instances   |
| -vm-padogrid   | /home/ec2-user/Hazelcast/padogrid_0.9.4-SNAPSHOT        | PADOGRID_HOME, EC2 instances    |
| -vm-workspaces | /home/ecs2-user/Hazelcast/workspaces                    | PADOGRID_WORKSPACES_HOME, EC2 instances |
| -vm-user       | ec2-user                                                | User name, EC2 instances        |
| -vm-key        | /Users/dpark/Work/aws/dpark.pem                         | Private key file, local file system |


## Configure Cluster

### `cluster.properties`

We launched `t2.micro` instances which only have 1 GB of memory. We need to lower the Hazelcast member heap size to below this value. Edit the `cluster.properties` file as follows:

```bash
switch_workspace ws-aws-hazelcast
switch_cluster myhz
vi etc/cluster.properties
```

Change the heap and host properties in that file as follows:

```bash
# Lower the heap size from 1g to 512m
heap.min=512m
heap.max=512m
```

Let's set `mc.host` to the Management Center IP address. Note that the `create_workspace` command created the `myhz` cluster by executing the `create_cluster` command, which by default sets the first VM host you specified using the `-vm` option as the Management Center host.

```bash
# Set the first VM as the management center (us-east-2c zone)
mc.host=3.19.14.241 
```

Now, set the `vm.hosts` property to the remaining hosts. Note also that the `create_cluster` command automatically sets this property to the value of the `-vm` option. We just need to remove the first VM host in the list which we will use only for the Management Center host.

```bash
# Rest of the 4 VMs for members
vm.hosts=3.135.241.115,52.14.100.181,3.135.226.150,18.216.40.10
```

### hazelcast.xml

```bash
switch_workspace ws-aws-hazelcast
switch_cluster myhz
vi etc/hazelcast.xml
```

Hazelcast provides an EC2 discovery service which discovers EC2 instances along with their metadata such as availability zone information for configuring zone-aware HA. Configure the discovery service as shown below with your access key and secret access IDs. Also, configure the partition group to `ZONE_AWARE`.

```xml
<hazelcast ...>
    ...
	<network>
        ...
		<join>
			<multicast enabled="false"></multicast>
			<aws enabled="true">
				<access-key>your-access-key</access-key>
				<secret-key>your-secret-key</secret-key>
				<region>us-east-2</region>
				<security-group-name>hazelcast-cluster</security-group-name>
				<tag-key>hzaddon</tag-key>
				<tag-value>aws-cluster</tag-value>
				<hz-port>5701</hz-port>
				<connection-retries>3</connection-retries>
			</aws>
		</join>
        ...
    </network>
    <partition-group enabled="true" group-type="ZONE_AWARE"></partition-group>
    ...
</hazelcast>
```

## Optional: EncryptionReplacer

Hazelcast EncryptionReplacer allows you to replace encrypted variables. We can use it to optionally encrypt the AWS access and secret keys. For our exexample, let's supply a password file and use its content as a part of the encryption password. The `my-password.txt` file used in the following example can contain any text that you want to make a part of the encryption password. You can find further details from the [Hazelcast manual](https://docs.hazelcast.org/docs/latest/manual/html-single/).

```bash
# Encrypt "your-access-key"
java -cp hazelcast-enterprise-all-4.1.1.jar \
-DpasswordFile=my-password.txt \
-DpasswordUserProperties=false \
com.hazelcast.config.replacer.EncryptionReplacer "your-access-key"
```

Output:

```console
$ENC{mHxl92a2Bwo=:531:QFfLsv3cLkytFssIlyTD8w==}
```

```bash
# Encrypt "your-secret-key"
java -cp hazelcast-enterprise-all-4.1.1.jar \
-DpasswordFile=my-password.txt \
-DpasswordUserProperties=false \
com.hazelcast.config.replacer.EncryptionReplacer "your-secret-key"
```

Output:

```console
$ENC{kFhAZFHzMtU=:531:Q4nLcHpGb5i01blExoUXog==}
```

The encrypted keys are then placed in the configuration file along with the EncryptionReplacer properties as follows.

```xml
<hazelcast ...>
    ...
    <config-replacers>
        <replacer class-name="com.hazelcast.config.replacer.EncryptionReplacer">
            <properties>
                <property name="passwordFile">/home/ec2-user/Hazelcast/workspaces/ws-aws-hazelcast/clusters/myhz/etc/my-password.txt</property>
                <property name="passwordUserProperties">false</property>
            </properties>
        </replacer>
    </config-replacers>

	<network>
        ...
        <join>
            <multicast enabled="false"></multicast>
            <aws enabled="true">
                <access-key>$ENC{mHxl92a2Bwo=:531:QFfLsv3cLkytFssIlyTD8w==}</access-key>
                <secret-key>$ENC{kFhAZFHzMtU=:531:Q4nLcHpGb5i01blExoUXog==}</secret-key>
                <region>us-east-2</region>
                <security-group-name>hazelcast-cluster</security-group-name>
                <tag-key>hzaddon</tag-key>
                <tag-value>aws-cluster</tag-value>
                <hz-port>5701</hz-port>
                <connection-retries>3</connection-retries>
            </aws>
        </join>
        ...
    </network>
    <partition-group enabled="true" group-type="ZONE_AWARE"></partition-group>
    ...
</hazelcast>
```

## Hazelcast License Keys

For our example, we have installed Hazelcast Enterprise which requires a license key. The license keys are normally placed in the RWE `.hazelcastenv.sh` file (`$PADOGRID_WORKSPACES_HOME/.hazelcastenv.sh`), which is synchronized when you execute the `vm_sync` command (see next section). If you need to use license keys other than the ones set in the `.hazelcastenv.sh` file then you can set them in the workspace's `setenv.sh` file, which overrides the environment variables set in the `.hazelcastenv.sh` file.

```console
# Change directory to the current workspace, 'ws-aws-hazelcast', i.e., $PADOGRID_WORKSPACE
cd_workspace
vi setenv.sh
```

Add the license keys in `setenv.sh` to override `.hazelcastenv.sh` (Do this only if you need to override the license keys set in `.hazelcastenv.sh`):

```bash
# Hazelcast IMDG license
IMDG_LICENSE_KEY=***
#Jet license
JET_LICENSE_KEY=***
# Management Center
MC_LICENSE_KEY=***
```

## Sync VMs

Run `vm_sync` to synchronize the workspace.

```console
vm_sync
```

The above command reports the following:

```console
Deploying padogrid_0.9.4-SNAPSHOT to 3.19.14.241...
Deploying padogrid_0.9.4-SNAPSHOT to 3.135.241.115...
Deploying padogrid_0.9.4-SNAPSHOT to 52.14.100.181...
Deploying padogrid_0.9.4-SNAPSHOT to 3.135.226.150...
Deploying padogrid_0.9.4-SNAPSHOT to 18.216.40.10...

Workspace sync: ws-aws-hazelcast
   Synchronizing 3.19.14.241...
   Synchronizing 3.135.241.115...
   Synchronizing 52.14.100.181...
   Synchronizing 3.135.226.150...
   Synchronizing 18.216.40.10...
------------------------------------------------------------------------------------------
WARNING:
/home/ec2-user/Hazelcast/jdk1.8.0_271
   JDK not installed on the following VMs. The workspace will not be operational
   until you install JDK on these VMs.
       3.19.14.241 3.135.241.115 52.14.100.181 3.135.226.150 18.216.40.10

VM Java Home Path:
      /home/ec2-user/Hazelcast/jdk1.8.0_271

To install Java on the above VMs, download the correct version of JDK and execute 'vm_install'.
Example:
   vm_install -java jdk1.8.0_271.tar.gz
------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------
WARNING:
   Hazelcast is not installed on the following VMs. The workspace will not be operational
   until you install Hazelcast on these VMs.
       3.19.14.241 3.135.241.115 52.14.100.181 3.135.226.150 18.216.40.10

VM Hazelcast Path:
    /home/ec2-user/Hazelcast/hazelcast-enterprise-4.1.1

To install Hazelcast on the above VMs, download the correct version of Hazelcast and execute 'vm_install'.
Example:
   vm_install -product hazelcast-enterprise-4.1.1.tar.gz
------------------------------------------------------------------------------------------
Workspace sync complete.
```

## Install Software

`vm_sync` will display warning messages similar to the output shown above since the new EC2 instances do not have the required software installed. Download the required software and install them by running the `vm_install` command as shown in the following example.

```console
vm_install -java ~/Downloads/jdk-8u271-linux-x64.tar.gz \
           -product ~/Downloads/hazelcast-enterprise-4.1.1.tar.gz
```

## Start Cluster

Start the cluster.

```console
start_cluster
```

## Monitor Cluster

To monitor the cluster:

```console
show_cluster
```

## View Log

To view logs:

```console
# member1
show_log

# member2
show_log -num 2
```

## Management Center

We've configured PadoGrid to run the Management Center on one of the VMs.

Start the Management Center.

```console
start_mc
```

The `start_mc` command will display the Management Center URL with the internal host name. To get the URL with the public IP address, run the `show_mc` command.

```console
show_mc
```

 For our example, it displays the following:
 
 ```console
 ----------------------------------------------------------------
        WORKSPACE: /home/ec2-user/Hazelcast/workspaces/ws-aws-hazelcast
             Name: myhz-mc-8080
            STATE: Running
              PID: 4777
          Cluster: myhz
       Deployment: VM
              URL: http://3.19.14.241:8080/hazelcast-mancenter
----------------------------------------------------------------
```

## Test Cluster

You can run the `perf_test` app to ingest data into the cluster and monitor the map sizes increase from the Management Center.

First, create the `perf_test` app and edit its configuration file.

```console
create_app
cd_app perf_test
vi etc/hazelcast-client.xml
```

Add the same EC2 discovery settings in the `client-cache.xml` file as we did for the cluster. If you will be running the client app from outside the EC2 environment then you must also add the `<use-public-ip>` element as shown below.

```xml
<hazelcast-client ...>
...
   <network>
      <aws enabled="true">
         <access-key>your-access-key</access-key>
         <secret-key>your-secret-key2</secret-key>
         <region>us-east-2</region>
         <security-group-name>hazelcast-cluster</security-group-name>
         <tag-key>hzaddon</tag-key>
         <tag-value>aws-cluster</tag-value>
         <hz-port>5701</hz-port>
         <connection-retries>3</connection-retries>
         <!-- For running apps outside EC2 -->
         <use-public-ip>true</use-public-ip>
      </aws>
   </network>
...
<hazelcast-client>
```

Ingest data into the cluster.

```console
cd bin_sh
./test_ingestion -run
```

You should see the cluster filling up with data from the Management Center.

### Including Additional EC2 Instances

You can include additional EC2 instances to the workspace by entering the new instance IP addresses in the workspace `setenv.sh` file. Let's launch a new EC2 instance for running client apps. We ran the `perf_test` app locally from your laptop in the previous section. We'll run the same app from the new EC2 instance you launched. For our example, the new EC2 instance has the following IP address.

| Name       | IP Address     | 
| ---------- | -------------- |
| client     | 3.18.102.53    |

Let's add the IP address to the workspace `setenv.sh` file.

```console
cd_workspace
vi setenv.sh
```

Append the new IP address (`3.18.102.53`) to the VM_HOSTS environment variable as follows:

```bash
VM_HOSTS="3.18.113.154 3.21.44.203 18.218.42.247 18.222.225.117 18.188.216.237,3.18.102.53"
```

After saving the `setenv.sh` file, run `vm_sync` to synchronize the VMs so that the new instance will have `hazelcast-addon` installed.

```console
vm_sync
```

The `vm_sync` command output should be similar to what we have seen before.

```console
Deploying hazelcast-addon_0.9.4-SNAPSHOT to 3.18.102.53...

Workspace sync: ws-aws-hazelcast
   Synchronizing 3.19.14.241...
   Synchronizing 3.135.241.115...
   Synchronizing 52.14.100.181...
   Synchronizing 3.135.226.150...
   Synchronizing 18.216.40.10...
   Synchronizing 3.18.102.53...
------------------------------------------------------------------------------------------
WARNING:
/home/ec2-user/Hazelcast/jdk1.8.0_271
   JDK not installed on the following VMs. The workspace will not be operational
   until you install JDK on these VMs.
       3.18.102.53

VM Java Home Path:
      /home/ec2-user/Hazelcast/jdk1.8.0_271

To install Java on the above VMs, download the correct version of JDK and execute 'vm_install'.
Example:
   vm_install -java jdk1.8.0_271.tar.gz
------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------
WARNING:
   Hazelcast is not installed on the following VMs. The workspace will not be operational
   until you install Hazelcast on these VMs.
       3.18.102.53

VM Hazelcast Path:
    /home/ec2-user/Hazelcast/hazelcast-enterprise-4.1.1

To install Hazelcast on the above VMs, download the correct version of Hazelcast and execute 'vm_install'.
Example:
   vm_install -product hazelcast-enterprise-4.1.1.tar.gz
------------------------------------------------------------------------------------------
Workspace sync complete.
```

Let's install Java and Hazelcast as before.

```console
vm_install -java ~/Downloads/jdk-8u271-linux-x64.tar.gz \
           -product ~/Downloads/hazelcast-enterprise-4.1.1.tar.gz
```

### Running Apps from EC2 Instances

Let's login to the new EC2 instance and run the `perf_test` app from there.

```console
# First change directory to the workspace where the key file (dpark.pem) is located.
cd_workspace

# ssh into the client VM
ssh -i dpark.pem ec2-user@3.18.102.53
```

We need to initialize PadoGrid before we can run apps. Let's do this in `.bashrc` so that it is done automatically when we login next time.

```console
echo ". /home/ec2-user/Hazelcast/workspaces/initenv.sh -quiet" >> ~/.bashrc
. ~/.bashrc
```

When we ran `vm_sync` earlier, it also deployed the `perf_test` app to all the VMs. Note that we set the `<use-public-ip>` element was set to `true`. If you have the security group set differently than our example, you may need to change this value to `false` so that the app uses the internal IP instead. 

Edit `etc/hazelcast-client.xml`

```console
cd_app perf_test
vi etc/hazelcast-client.xml
```

Set `<use-public-ip>` to false.

```xml
<hazelcast-client ...>
...
   <network>
      <aws enabled="true">
         ...
         <!-- For running apps inside EC2 -->
         <use-public-ip>false</use-public-ip>
      </aws>
   </network>
...
<hazelcast-client>
```

Run `test_ingestion`.

```
cd bin_sh
./test_ingestion -run
```

## Preserving Workspace

If you terminate the EC2 instances without removing the workspace, then your workspace will be preserved on your local machine. This means you can later reactivate the workspace by simply launching new EC2 instances and configuring the workspace with the new public IP addresses. The following link provides step-by-step instructions describing how to reactivate VM workspaces.

[Reactivating Hazelcast Workspaces on AWS EC2](Reactivating-Hazelcast-Workspaces-on-AWS-EC2.md)

## Teardown

1. Stop the cluster

If you want to remove the cluster from all the VMs, then you must first stop the cluster and execute the `remove_cluster` command.

```console
# Stop cluster and management center
stop_cluster 
stop_mc
```

2. Remove the workspace

If you want to preserve the workspace so that you can later reactivate it then skip this step.

```console
# Simulate removing workspace from all VMs. Displays removal steps but does not
# actually remove the workspace.
remove_workspace -workspace ws-aws-hazelcast -simulate

# Remove workspace from all VMs. Runs in interactive mode.
remove_workspace -workspace ws-aws-hazelcast
```

3. Terminate the EC2 instances

From the EC2 Dashboard terminate the EC2 instances.

---

**[◀️ Hazelcast Workspaces on VMs](Hazelcast-Workspaces-on-VMs) :link: [Reactivating Hazelcast Workspaces on AWS EC2 ▶️](Reactivating-Hazelcast-Workspaces-on-AWS-EC2)**
