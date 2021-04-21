**[◀️  Running Clusters ▶️](Running-Clusters) :link: [Running Clusters Independent of PadoGrid ▶️](Running-Clusters-Independent-of-PadoGrid)**

----

Running multiple clusters on your local machine requires careful selection of unique ports to prevent conflicts. This section lists the default port numbers of each product and provides a non-conflicting multi-cluster example.

## Default Port Numbers

### Geode/GemFire

| Property                           | Port  | Default  |
| ---------------------------------- | ----- | -------- |
| locator.tcp.startPort              | \***10334** | required |
| locator.jmx.manager.http.startPort |  \*7070 | enabled  |
| locator.jmx.manager.startPort      |  9051 | enabled  |
| tcp.startPort                      | \*40404 | required |
| http.startPort                     |  7080 | enabled  |
| debug.startPort                    |  9101 | enabled  |
| jmx.startPort                      | 12001 | enabled  |
| prometheus.startPort               |  8091 | enabled  |
| locator.debug.startPort            |  9201 | disabled |
| locator.jmx.startPort              | 12101 | disabled |
| locator.prometheus.startPort       |  8191 | disabled |

\* Factory default port numbers

## Hazelcast/Jet

| Property                           | Port  | Default  |
| ---------------------------------- | ----- | -------- |
| tcp.startPort                      |  \***5701** | required |
| debug.startPort                    |  9401 | enabled |
| jmx.startPort                      | 12201 | enabled  |
| prometheus.startPort               |  8291 | enabled  |
| mc.http.port                       |  \*8080 | enabled  |
| mc.jmx.port                        |  9301 | enabled  |
| mc.jmx.rmi.port                    |  9351 | enabled  |
| mc.https.port                      |  \*8443 | disabled |

\* Factory default port numbers

##  SnappyData

| Property                           | Port  | Default  |
| ---------------------------------- | ----- | -------- |
| locator.tcp.startPort              | \***10334** | required |
| spark.ui.port (leader)             |  \*5050 | required | 
| tcp.startPort (server)             | \*40404 | required | 
| locator.jmx.manager.http.startPort |  \*7070 | enabled  |
| locator.jmx.manager.startPort      |  9051 | enabled  |
| debug.startPort                    |  9101 | enabled  |
| jmx.startPort                      | 12001 | enabled  |
| prometheus.startPort               |  8091 | enabled  |
| locator.prometheus.startPort       |  8191 | disabled |
| locator.debug.startPort            |  9201 | disabled |
| locator.jmx.startPort              | 12101 | disabled |
| leader.debug.startPort             |  9206 | disabled |
| leader.jmx.startPort               | 12106 | disabled |
| leader.prometheus.startPort        |  8196 | disabled |

\* Factory default port numbers

## Coherence

| Property                           | Port  | Default  |
| ---------------------------------- | ----- | -------- |
| tcp.startPort                      |  \***9000** | required |
| debug.startPort                    |  9401 | enabled  |
| jmx.startPort                      | 12401 | enabled  |
| prometheus.startPort               |  8391 | enabled  |

\* Factory default port numbers

## Spark

| Property                           | Port  | Default  |
| ---------------------------------- | ----- | -------- |
| master.tcp.startPort               |  \***7077** | required |
| master.webui.startPort             |  \*8080 | required |
| tcp.startPort                      | 60000 | required |
| webui.startPort                    |  \*8081 | required |
| debug.startPort                    |  9101 | enabled  |
| jmx.startPort                      | 12501 | enabled  |
| master.debug.startPort             |  9201 | disabled |
| master.jmx.startPort               | 12601 | disabled |
| master.prometheus.startPort        |  8191 | disabled |

\* Factory default port numbers

## Starting All Products

To start all products in your local environment, you must first change the conflicting port numbers.

The following products do not have port conflicts. They can be run together with the default port numbers.

- Geode/GemFire
- Hazelcast/Jet
- Coherence

SnappyData and Spark port numbers conflict with Geode and Hazelcast.

### Non-Conflicting Cluster Example

The following example commands create clusters in a workspace with non-conflicting ports. Once created, you can start all of them with the `start_workspace` command.

```bash
make_cluster -product geode -cluster mygeode
make_cluster -product hazelcast -cluster myhz
make_cluster -product coherence -cluster mycoherence

# To avoid geode/gemfire port conflicts (default: 10334)
make_cluster -product gemfire -cluster mygemfire -port 10434

# To avoid hazelcast/jet port conflicts (default: 5701)
make_cluster -product jet -cluster myjet -port 5751

# To avoid hazelcast/spark port conflicts (default: 7077)
make_cluster -product spark -cluster myspark -port 7977

# To avoid geode/snappdata port conflicts (default: 10334)
make_cluster -product snappydata -cluster mysnappy -port 11334
```

To start all of the clusters:

```bash
start_workspace
```

----

**[◀️  Running Clusters ▶️](Running-Clusters) :link: [Running Clusters Independent of PadoGrid ▶️](Running-Clusters-Independent-of-PadoGrid)**
