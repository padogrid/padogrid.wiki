**[◀️  Installing Building Mosquitto](Installing-Building-Mosquitto) :link: [MQTT `perf_test` App ▶️](MQTT-perf_test-app)**

---

## Starting Mosquitto Cluster

PadoGrid clusters Mosquitto brokers like any other clustering products. The same cluster lifecycle management commands apply to Mosquitto brokers. For example, the following commands create and run a new default cluster named `mymosquitto` consisting of three (3) Mossquitto brokers.

```bash
make_cluster -product mosquitto
switch_cluster mymosquitto
start_cluster
```

## Running `perf_test`

PadoGrid also provides the `perf_test` app for measuring MQTT broker performance metrics. As with other products, you create and run an instance of the `perf_test` app as follows.

Open two terminals and execute the following.

**Terminal 1**

```bash
create_app -product mosquitto -app perf_test -name perf_test_mosquitto
cd_app perf_test_mosquitto/bin_sh
./subscribe_topic test/#
```

**Terminal 2**

```bash
cd_app perf_test_mosquitto/bin_sh
./test_group -run
```

By default, the `test_group` script concurrently publishes data to two topics, `test/topic1` and `test/topic2`. The first topic publishes 1 KiB payloads, and the second topic publishes 10 KiB payloads. You can view the throughput and latency metrics recorded in the `results` directory. You should see the subscriber (Terminal 1) receiving messages from the two topics.

## Virtual Clusters

To provide clustering services for Mosquitto which does not support clustering and HA, PadoGrid provides the `HaMqttClient` API that can be used to create *virtual clusters* from the client applications. `HaMqttClient` is driven by Paho, allowing a client application to cluster any Paho supported MQTT brokers such as Mosquitto.

Creating a virtual cluster is typically done in a configuration file. For example, the `perf_test` app is configured as follows.

```yaml
persistence:
  className: MqttDefaultFilePersistence
  properties:
    - key: path
      value: ${persistence.dir}
clusters:
  - name: ${cluster.name}
    connection:
      serverURIs: [tcp://localhost:1883-1885]
```

The `persistence` element defines the Paho's persistence settings. `HaMqttClient` supports Paho's `MemoryPersistence` and `MqttDefaultFilePersistence` along with application custom classes. The `properties` element defines the arguments to the persistence class. In the example, it sets the `path` property to the system property `persistence.dir`, which `perf_test` supplies with the JVM argument `-Dpersistence.dir`.

:pencil2: You can pass in system properties using the `${}` notation and environment variables using the `${env:}` notation in the configuration file.

The `clusters` element defines the virtual cluster name, which must be unique within the configuration file.

The `connection` element is equivalent to Paho's `MqttConnectionOptions`. You can configure any options supported by `MqttConnectionOptions` using this element.

The most important `connection` option is `serverURIs`. It is required to create a vritual cluster. By default. `HaMqttClient` sets this option to `[tcp://localhost:1883-1885]` as shown above. This effectively clusters three (3) brokers with port numbers, 1883, 1884, and 1885 running on `localhost`.

The `serverURIs` option supports the range wildcard, `-`, for listing ports and the last octet of IPv4 addresses.

```console
tcp|ssl|ws|wss://<host-name>[:<port-range>]
tcp|ssl|ws|wss://<IPv3>.<octet-range>[:port-range]
```

The following shows the use of the range wildcard.

**Supported**

```console
# defaults to port 1883
tcp://10.1.2.1-10
tcp://10.1.2.1-10:1883
tcp://10.1.2.1-10:1883-1885
tcp://test.mosquitto.org:1883-1884
```

**Not Supported**

```console
tcp://10.1.2-5.1
tcp://10.1.2-5.1
tcp://10.1-2.2.1
tcp://10-12.1.2.1
# IPv6 is not supported
```

`HaMqttClient` supports four protocols as Paho: `tcp`, `ssl`, `ws`, and `wss`.

`serverURIs` can mix different protocols. For example, the following creates a virtual cluster with tcp and websockets.

```yaml
clusters:
  - name: ${cluster.name}
    connection:
      serverURIs: [tcp://test.mosquitto.org:1883-1884, ws://broker.emqx.io:8083]
```

## Working with Multiple Clusters

You can configure any number of virtual clusters limited only by the your machine's available system resources. By default, each cluster attempts to make connections to all brokers. If you have too many clusters and brokers, then you could potentially run out of system resources such as file descriptors, CPUs, and memory. Given the lightness of MQTT, however, you can easily cluster thousands of brokers.

The `clusters` element takes an array of clusters. It is important that each cluster has a unique name, otherwise, one will overwrite another. The following shows an example.

```yaml
clusters:
  - name: mqtt-test
    connection:
      serverURIs: [tcp://test.mosquitto.org:1883-1884, tcp://broker.emqx.io:8083]
  - name: mylocal
    connection:
      serverURIs: [tcp://localhost:1883-1885]
  - name: enterprise
    connection:
      serverURIs: [tcp://10.1.2.1-5]
```

The example above has three (3) clusters defined. The `mqtt-test` cluster clusters the brokers available on the Internet. These brokers are free to use and maintained by the respective companies. The `mylocal` cluster clusters a set of localhost brokers. The `enterprise` cluster clusters a range of IP addresses with the default port, 1883.

Using the `HaMqttClient` API, you obtain each instance by name as follows.

```java
HaMqttClient mqttTestCluster = HaCluster.getHaMqttClient("mqtt-test");
HaMqttClient mylocalCluster = HaCluster.getHaMqttClient("mylocal");
HaMqttClient enterpriseCluster = HaCluster.getHaMqttClient("enterprise");
```

Once you have an `HaMqttClient` instance, you can use the same Paho's `MqttClient` API to access the cluster. There is no difference in API between `MattClient` and `HaMqttClient` as shown in the example below. The primary benefit of `HaMqttClient` is that it provides a single entry point to a cluster consisting of many brokers.

```java
myTestCluster.subscribe(new MqttCallback() {...});
myTestCluster.publish("test/topic1", "hello, world".getBytes(), 2, false);
myTestCluster.disconnect();
myTestCluster.close();
```

## Bridging Clusters

`Mosquitto` supports broker bridges for forwarding messages from broker to broker. Bridging is important for those applications that do not have direct access to edge brokers. By bridging a central broker and and edge brokers, applications can send or receive data to or from the edge brokers via the central broker.

`HaMqttClient` also supports bridging similar to Mosquitto's except that it is done from the client side.

- Bridge clusters as opposed to brokers
- Filter topics to control both incoming and outgoing messages
- Option to override QoS per topic filter

The subsequent sections show how applications can access edge clusters via an enterprise (central) cluster.

### Example 1: Bridging Incoming Messages

This example shows how to configure the application to receive filtered messages from the edge cluster and forward them to the enterprise cluster. It does not override the edge cluster's QoS. The default QoS value of -1 passes on the subscriber's QoS to the publisher that forwards the messages.

```yaml
clusters:
  - name: edge
    connection:
      serverURIs: [tcp://localhost:31001-31020]
    bridges:
      # 'in' fowards incoming messages to the target cluster, 'enterprise'
      in:
        - cluster: cluster-enterprise
          topicFilters: [test/#]
          qos: -1
  - name: enterprise
    connection:
      serverURIs: [tcp://localhost:32001-32010]
```

### Example 2: Bridging Outgoing Messages

This example shows how to configure the application to send the messages to the edge cluster which in turn sends filtered messages to the enterprise cluster. It overrides the edge cluster's QoS with 2.

```yaml
clusters:
  - name: edge
    connection:
      serverURIs: [tcp://localhost:31001-31020]
    bridges:
      # 'out' sends outgoing messages to the target cluster, 'enterprise'
      out:
        - cluster: enterprise
          topicFilters: [test/#]
          qos: 2
  - name: cluster-enterprise
    connection:
      serverURIs: [tcp://localhost:32001-32010]
```

### No HA Support for Bridged Clusters

Because the virtual clusters are maintained by the application, there is no HA support for bridged clusters, and therefore, data loss may occur but only for incoming bridges.

For incoming bridges, if the application goes down, then the enterprise application connected to the enterprise cluster stops receiving data. The edge applications connected to the edge cluster may continue to send data but they never reach the enterprise application since the bridge that the application hosts has been taken out. This leads to data loss.

For outgoing bridges, since the application itself is publishing data, if the application goes down, no additional data will be sent. This means there is no data loss since data is no longer published.

If data loss is of a concern, then bridging outgoing messages may solve your problem but it does have one caveat. It must be configured at the edge devices. Each edge device must have access to the enterprise cluster, which may not be feasible for your company. 

So, how do we solve this problem? Meet [Sticky Clusters](#sticky-clusters). To solve this problem, first, we need to understand FoS.

## FoS (Failover Service)

FoS provides a failover service over MQTT brokers. Like QoS, FoS has four (4) levels of service: -1, 0, 1, and 2.

### FoS -1 - all subscribers, all connections

FoS -1 is the default level. It makes subscriptions and connections to all endpoints.

### FoS 0 - one subscriber, two connections

This level opens connections to two endpoints, but sticks topic subscriptions only to one endpoint. No subscriptions are made to the other endpoint. Only when the sticky endpoint fails, subscriptions are made to the other endpoint at that time. Failover is quick but there is a subscription delay which could lead to a brief period of data loss.

### FoS 1 - two subscribers, two connections

Like FoS 0, this level opens two (2) connections but increases the number of endpoints that make subscriptions to two (2). That means, with FoS 1, `HaMqttClient` receives duplicate messages, one from each endpoint. `HaMqttClient`, however, sticks to one of the endpoints and delivers data only from that endpoint to the application. It discards the data from the other endpoint. The other endpoint is a standby and replaces the sticky endpoint upon failure. Failover is immediate with no data loss.

### FoS 2 - select subscribers, select connections

FoS 2 allows configuration of both `subscriberCount` and `liveEndpointCount`. By default, FoS 2 makes subscriptions to all of the endpoints. This is rather expensive and wasteful if there are many endpoints. The higher the counts the higher the HA but at the expense of higher volume of duplicate data and higher network traffic.

## FoS Parameters

FoS simplifies the subscription configuration by overriding the following parameters.

| Parameter           | Default Value   | Description |
| ------------------  | --------------- | ----------- |
| `fos`               | `-1`            | Failover Service level. Valid values are `-1`, `0`, `1`, `2`. |
| `subscriberCount`   | `-1`            | Maximum number of clients allowed to make suscriptions. `-1` for all clients. |
| `liveEndpointCount` | `-1`            | Maximum number of client connections allowed. `-1` for all clients.|

FoS overrides the default values of the above parameters as shown in the table below. For example, `fos: 0` sets `subscriberCount: 1` and `liveEndpointCount: 2`. These parameters are hard wired and not configurable for FoS -1, 0, and 1. To configure them, use FoS 2. If FoS is not set or invalid, then `HaMqttClient` defaults to FoS -1.

| `fos`   | `subscriberCount` | `liveEndpointCount` | Parameters Configurable? |
| ------- | ----------------- | ------------------- | ------------------------ |
| `-1`    | **`-1`**          | **`-1`**            | No                       |
| `0`     | **`1`**           | **`2`**             | No                       |
| `1`     | **`2`**           | **`2`**             | No                       |
| `2`     | -1                | `-1`                | Yes                      |

The above table shows the fixed values that cannot be configured in bold font.

## Sticky Clusters

A sticky cluster is a special cluster that sticks to a single broker for all subscriptions. By sticking to one broker, it blocks the delivery of data from other brokers in the cluster. This pattern is particularly useful for bridging brokers with HA intact. For this reason, it is also called a *proxy* cluster.

To create a proxy cluster, we also need help from the MQTT brokers. The brokers must be capable of providing the following bridging services.

1. Ability to bridge multiple brokers.
2. Ability to prevent cyclic (looping) messages. The bridged brokers must not send messages back to the originated broker.

Mosquitto supports #1, but unfortunately, support for #2 seems to be broken (v2.0.15). It looks like the fix described in [Issue #1263](https://github.com/eclipse/mosquitto/issues/1263) has never materialized.

Assuming you are able to bridge brokers and FoS set to 0, 1, or 2, you can create a virtual cluster with HA fully intact. These FoS levels stick to a single broker to guarantee the delivery of non-duplicate data to the application. Creating a sticky cluster is quite simple. Set `fos` and `serverURIs` as shown in the following example.

```yaml
clusters:
  - name: enterprise
    fos: 1
    connection:
      serverURIs: [tcp://localhost:32001-32010]
```

## FoS Selection Guidelines

It is important that you select the right FoS level for your application based on the following guidelines. 

- Do NOT set FoS (or set it to -1) if you do not have bridged brokers.

- Always start with FoS 1 to avoid data loss during failover.

- Select FoS 2 if your application requires additional protection from data loss due to unstable endpoints. If your cluster includes endpoints that are running in an unstable environment then you can increase `subscriberCount` and `liveEndpointCount` to increase HA which effectively stabilizes the environment.

- Select FoS 0 if your application can tolerate a brief period of data loss during failover and has resource contraints. 

---

**[◀️  Installing Building Mosquitto](Installing-Building-Mosquitto) :link: [MQTT `perf_test` App ▶️](MQTT-perf_test-app)**
