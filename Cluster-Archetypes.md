**[◀️  Clustering MQTT](Clustering-MQTT) :link: [MQTT `perf_test` App ▶️](MQTT-perf_test-app)**

---

Virtual cluster configuration possibilities can be summarized in seven (7) archetypes. Each archetype represents a messaging architecture that applications can select and apply based their requirements.

--- 

## Archetype 1

Archetype 1 refers to a baseline virtual cluster providing the effect of a *fan-out* architecture: **one publisher and many subscribers**. In Archetype 1, the receiver subscribes to all the brokers in the virtual cluster. The sender delivers each message using a single publisher that is connected to one of the brokers and the receiver receives the message from that broker. The publisher is selected by one of the following methods. The default method is `publisherType: STICKY`. The publisher "sticks" to one endpoint for all operations.

- By `publisherType`. Valid values are `STICKY`, `RANDOM`, `ROUND_ROBIN`, and `ALL`.
- By endpoint name. Each endpoint is identifiable by a unqiue name.
- By topic base. Each endpoint can be tied to a topic base.

```yaml
clusters:
  - name: edge
    connection:
      serverURIs: [tcp://localhost:1883-1892]
```

![Archetype 1](images/mqtt-archetype1.drawio.png)

---

## Archetype 2

Archetype 2 is inverse of Archetype 1. Instead of targeting individual brokers, it targets all brokers in the virutal cluster providing the effect of a *fan-in* architecture: **many publishers and one subscriber**. Since each receiver has one active subscriber, they receive non-duplicate messages from one of the brokers. As far as the application is concerned, there is no difference between Archetype 1 and Archetype 2. They both send and receive messages via their respective virtual cluster. Archetype 2 is useful in an environment where the reachability of IoT devices is not guaranteed due to poor wireless networks, device mobility and failures, firewalls, etc. Unlike Archetype 1, which expects a stable network for the publisher to reach all the IoT devices, Archetype 2 broadcasts to all the brokers allowing each IoT device to receive data regardless of the network issues.

```yaml
defaultCluster: edge
clusters:
  - name: edge
    fos: 3
    publisherType: ALL
    subscriberCount: 2
    connection:
      serverURIs: [tcp://localhost:1883-1892]
```

![Archetype 2](images/mqtt-archetype2.drawio.png)

---

## Archetype 3

Archetype 3 refers to Archetype 1 that targets endpoints for message delivery. An endpoint can be targeted by its endpoint name or topic base. If `topicBase` is not specified, then `defaultTopicBase` is used.

```yaml
clusters:
  - name: archetype3
    defaultTopicBase: test/
    endpoints:
      - name: special-node
        endpoint: tcp://localhost:1885
        topicBase: test/special
    connection:
      serverURIs: [tcp://localhost:1883-1892]
```

![Archetype 3](images/mqtt-archetype3.drawio.png)

---

## Archetype 4

Archetype 4 creates an incoming bridge.

```yaml
clusters:
  - name: edge
    connection:
      serverURIs: [tcp://localhost:1883-1892]
    bridges:
      in:
        - cluster: enterprise
          topicFilters: [test/#]
          qos: -1
  - name: enterprise
    connection:
      serverURIs: [tcp://localhost:32001-32005]
```

![Archetype 4](images/mqtt-archetype4.drawio.png)

---

## Archetype 5

Archetype 5 creates an outgoing bridge.

```yaml
clusters:
  - name: edge
    connection:
      serverURIs: [tcp://localhost:1883-1892]
    bridges:
      out:
        - cluster: enterprise
          topicFilters: [test/#]
          qos: 2
  - name: enterprise
    connection:
      serverURIs: [tcp://localhost:32001-32005]
```

![Archetype 5](images/mqtt-archetype5.drawio.png)

---

## Archetype 6

Archetype 6 creates a sticky (proxy) virtual cluster that provides HA at the broker level. See [Sticky Clusters](https://github.com/padogrid/padogrid/wiki/Clustering-MQTT#sticky-clusters) for details.

```yaml
clusters:
  - name: sticky
    fos: 2
    connection:
      serverURIs: [tcp://localhost:31001-31002]
```

![Archetype 6](images/mqtt-archetype6.drawio.png)

---

## Archetype 7

Archetype 7 increases the level of availability and scalability of Archetype 6 by including additional clusters. Instead of limiting to two (2) brokers in Archetype 6, Archetype 7 creates multiple clusters to increase the number of brokers.

```yaml
clusters:
  - name: publisher
    fos: 3
    publisherType: ROUND_ROBIN
    subscriberCount: 0
    connection:
      serverURIs: [tcp://localhost:31001-31010]
  - name: subscriber
    connection:
      serverURIs:
        - tcp://localhost:31001
        - tcp://localhost:31003
        - tcp://localhost:31005
        - tcp://localhost:31007
        - tcp://localhost:31009
```

![Archetype 7](images/mqtt-archetype7.drawio.png)

---

**[◀️  Clustering MQTT](Clustering-MQTT) :link: [MQTT `perf_test` App ▶️](MQTT-perf_test-app)**
