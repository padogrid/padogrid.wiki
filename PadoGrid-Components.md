PadoGrid includes the following components:

1. Addon Library
   1. [Geode/GemFire](https://github.com/padogrid/padogrid/geode-core/)
   2. [Hazelcast/Jet](https://github.com/padogrid/padogrid/hazelcast-core/)
2. Cluster Lifecycle Management Scripts
   1. [Geode/GemFire](https://github.com/padogrid/padogrid/padogrid-deployment/src/main/resources/geode/bin_sh/)
   2. [Hazelcast/Jet](https://github.com/padogrid/padogrid/padogrid-deployment/src/main/resources/hazelcast/bin_sh/)
3. [Vagrant Pods](padogrid-deployment/src/main/resources/pods/)
4. [VMs (AWS, Azure, GCP, etc)](doc/VMs.md)
   1. [Workspaces on AWS EC2 Instances](https://github.com/padogrid/padogrid/doc/Workspaces-on-AWS-EC2-Instances.md)
   2. [Reactivating Workspaces on AWS EC2](https://github.com/padogrid/padogrid/doc/Reactivating-Workspaces-on-AWS-EC2.md)
5. Kubernetes
   1. [Geode/GemFire](padogrid-deployment/src/main/resources/geode/k8s/kustom)
   2. [Hazelcast/Jet](padogrid-deployment/src/main/resources/geode/k8s/kustom)
6. Docker
   1. [Geode/GemFire](padogrid-deployment/src/main/resources/hazelcast/docker/compose)
   2. [Hazelcast/Jet](padogrid-deployment/src/main/resources/hazelcast/docker/compose)
7. Apps
   1. Desktop
      1. [Hazelcast](padogrid-deployment/src/main/resources/hazelcast/apps/desktop)
   2. Grafana
      1. [Geode/GemFire](padogrid-deployment/src/main/resources/gedoe/apps/grafana)
      2. [Hazelcast](padogrid-deployment/src/main/resources/hazelcast/apps/grafana)
   3. perf_test
      1. [Geode/GemFire](padogrid-deployment/src/main/resources/geode/apps/perf_test)
      2. [Hazelcast](padogrid-deployment/src/main/resources/hazelcast/apps/perf_test)
   4. [jet_demo](padogrid-deployment/src/main/resources/hazelcast/apps/jet_demo)
8. [Bundles](understanding-bundles)

---

**[◀️ Supported Data Grid Products](Supported-Data-Grid-Products) :link: [Installing PadoGrid ▶️](Installing-PadoGrid)**