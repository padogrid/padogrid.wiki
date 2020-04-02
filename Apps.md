PadoGrid includes support for integrated apps that can readily be run in workspaces. Apps are provided as part of the PadoGrid distribution and part of bundles. Each app is preconfigured to run along side data grid clusters with detailed instructions. The following is a list of apps included in the PadoGrid distribution.

## Desktop

The `hazelcast-desktop` app is an HQL GUI app that is part of the Netcrest Pado distribution. You can view the entire list of Hazelcast maps and their contents by mouse clicks or executing HQL queries. 

[Go To Desktop](padogrid-deployment/src/main/resources/apps/desktop)

Desktop Repo: [https://github.com/netcrest/hazelcast-desktop](https://github.com/netcrest/hazelcast-desktop)

![Desktop Screenshot](images/desktop-screenshot.png)

## Grafana

PadoGrid works with Granfana and Prometheus out of the box. The `grafana` app includes perconfigured Grafana dashboards to monitor data grid clusters and a set of scripts to import and export your custom dashboards.

[Go To Grafana](padogrid-deployment/src/main/resources/apps/grafana)

![Grafana Screenshot](images/grafana-screenshot.png)

## perf_test

The `perf_test` app provides a set of scripts to run performance tests on data grid. You can create your own test cases to measure Geode/GemFire `Region` operations and `Function` transactions or Hazelcast `IMap` operations and `IExecutorService` transactions performed in the cluster.

[Go To `perf_test`](padogrid-deployment/src/main/resources/apps/perf_test)

## jet_demo

The `jet_demo` app provides example jobs that are readily available for you to submit to Jet. The source code is also included so that you can modify and experiment each job as needed.

[Go To `jet_demo`](padogrid-deployment/src/main/resources/apps/jet_demo)

---

**[◀️ Docker](Docker) :link: [Software-List ▶️](Software-List)**