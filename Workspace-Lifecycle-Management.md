**[◀️ Software List](Software-List) :link: [Creating RWE ▶️](Creating-RWE)**

---

The cluster lifecycle management commands work for all the supported data grid products. Prior to PadoGrid 0.9.6, you could only manage a single product per workspace. Starting PadoGrid 0.9.6, this limitation has been lifted so that you can create and manage any number of heterogenous products in a single workspace. For example, you can create Hazelcast, Jet, and Spark clusters in a workspace and start and stop all of them with the `start_workspace` and `stop_workspace` command. Of course, you can also start and stop each cluster individually by running the `start_cluster` and `stop_cluster` command.

Working with multiple products in a single host gives you the flexibility and simplicity of using local resources which translates to attaining optimal performance, but it does come with a price that Docker and Kubernetes eliminate: port number conflicts. With PadoGrid, however, port conflicts can be easily avoided by simply specifying the start port number using the `make_cluster -port` option. PadoGrid will automatically increment all the port numbers of the cluster using the difference between the start port number and the default port number as the increment factor.

The default ports for each product are documented in the following link with `make_cluster -port` examples.

[Default Port Numbers](Default-Port-Numbers.md)

---

**[◀️ Software List](Software-List) :link: [Creating RWE ▶️](Creating-RWE)**
