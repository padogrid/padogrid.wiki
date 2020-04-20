**[◀️ Apps](Apps) :link: [Workspace Lifecycle Management ▶️](Workspace-Lifecycle-Management)**

---

To run PadoGrid clusters and client apps on your local machine, PadoGrid requires only Java and a data grid product. If you want to take advantage of other features, you will need to install the additional software products listed below. *Note that in addition to this list, PadoGrid also supports the products included in bundles such as Kafka, databases, and etc.*

| Product | For | URL |
| ------- | --- | ----------- |
| Grafana | Cluster monitoring| [https://grafana.com/grafana/download](https://grafana.com/grafana/download) |
| Geode | Geode clusters | [https://geode.apache.org/releases/](https://geode.apache.org/releases/) |
| GemFire |Pivotal GemFire clusters | [https://network.pivotal.io/products/pivotal-gemfire](https://network.pivotal.io/products/pivotal-gemfire) |
| Hazelcast | Hazelcast clusters | [https://hazelcast.org/download/](https://hazelcast.org/download/) |
| Hazelcast Enterprise | Hazelcast Enterprise clusters | [https://hazelcast.com/download/customer/](https://hazelcast.com/download/customer/) |
| JDK | Hazelcast and apps | [https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html)|
| JQ | Grafana scripts that require JSON string parsing | [https://stedolan.github.io/jq](https://stedolan.github.io/jq) |
| Prometheus | Hazelcast JMX metrics streaming to Granfana | [ https://prometheus.io/download]( https://prometheus.io/download) |
| Vagrant | Pod creation | [https://www.vagrantup.com/downloads.html](https://www.vagrantup.com/downloads.html) |
| VirtualBox | VMs | [https://www.virtualbox.org](https://www.virtualbox.org) |

For creating pods, it is recommended that you install the following products in the same directory. **Make sure to install the Linux versions.**

- Grafana
- Hazelcast
- JDK
- JQ
- Prometheus

By default, the pod builder, for example, looks for these products in the `$PADOGRID_WORKSPACE/products` directory. For convenience, you can create a symbolic link to the actual directory where you installed the products. For example,

```console
# Make a directory where all the products will be installed
mkdir ~/Work/linux
tar xzf -C ~/Work/linux -xzf ~/Downloads/grafana-6.2.5.linux-amd64.tar.gz
tar xzf -C ~/Work/linux -xzf ~/Downloads/hazelcast-enterprise-3.12.6.tar.gz
tar xzf -C ~/Work/linux -xzf ~/Downloads/jdk-8u212-linux-x64.tar.gz
tar xzf -C ~/Work/linux -xzf ~/Downloads/prometheus-2.10.0.linux-amd64.tar.gz

# JQ download is the actual executable. Create a directory and rename it to jq.
mkdir ~/Work/linux/jq-1.6
chmod 755 ~/Downloads/jq-linux64 
mv ~/Downloads/jq-linux64 ~/Work/linux/jq-1.6/jq

# If you will be creating pods, then for convenience, create a symbolic link in
# the workspace directory.
cd_workspace
ln -s ~/Work/linux products
```

For JQ, the binary download is the actual executable. You will need to create a directory and rename the downloaded binary to `jq` in that directory as described in the above example.

---

**[◀️ Apps](Apps) :link: [Workspace Lifecycle Management ▶️](Workspace-Lifecycle-Management)**