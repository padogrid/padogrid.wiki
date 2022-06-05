**[◀️  KryoSerializer Generator](KryoSerializer-Generator) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH)**

---

Pado is a platform that federates data grids into a single logical data hub. The current implementation is limited to Geode/GemFire. Support for other data grid products may come in the future.

Pado has been fully integrated with PadoGrid, allowing Pado and its applications to seamlessly run in PadoGrid environments. You can setup a full blown Pado environment that federates Geode/GemFire clusters along with full support for PQL (Pado Query Language), Lucence, Temporal Data, IBiz, etc. that Pado offers. If you are only interested in Pado applications such as Pado Desktop, then you can also enable Pado Lite in Geode/GemFire. Pado Lite enables normal Geode/GemFire clusters to accept connections from Pado applications and provide full Pado services.

## Creating a single Pado cluster

```bash
create_cluster -type pado 
```

## Creating a single Pado Lite cluster

```bash
create_cluster -type pado-lite
```

## Creating federated Pado clusters

The following creates five (5) Pado clusters in the group named mypado_group and starts the entire group of five (5) clusters.

```bash
create_group -group mypado_group -prefix grid -count 5 -type pado
start_group -group mypado_group
```

---

**[◀️  KryoSerializer Generator](KryoSerializer-Generator) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH)**
