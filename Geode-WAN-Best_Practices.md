## Geode/GemFire WAN Best Practices

- Assign a unique distributed system ID. Its range is [0, 255]. If not set, -1. 

```bash
--J=-Ddistributed-system-id=1
```

- Implement [`GatewayConflictResolver`](https://geode.apache.org/releases/latest/javadoc/org/apache/geode/cache/util/GatewayConflictResolver.html) to handle conflicting events. See [Resolving Conflicting Events](https://docs.vmware.com/en/VMware-Tanzu-GemFire/9.15/tgf/GUID-developing-events-resolving_multisite_conflicts.html#topic_E97BB68748F14987916CD1A50E4B4542) for details.

- Implement [`GatewayEventFilter`](https://gemfire.docs.pivotal.io/apidocs/tgf-915/org/apache/geode/cache/wan/GatewayEventFilter.html) to filter outgoing WAN events. See [Filtering Events for Multi-Site (WAN) Distribution](https://docs.vmware.com/en/VMware-Tanzu-GemFire/9.15/tgf/GUID-developing-events-filtering_multisite_events.html) for details.

- If the order events must be kept then configure serial gateway senders.

