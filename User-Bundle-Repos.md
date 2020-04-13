In addition to PadogGrid's bundle repos, you can also include your own GitHub repos and other users' GitHub repos as part of the PadoGrid's catalog service. This allows PadoGrid users to share their bundles with other users.


## Adding Bundle Repos

There are two (2) ways to include GitHub repos to the bundle catalog service.

### 1. List GitHub Users in `~/.padogrid/setenv.sh`

List the GitHub user names in the `~/.padogrid/setenv.sh` file found in your home directory.

```console
vi ~/.padogrid/setenv.sh
```

Set the `GITHUB_USERS` environment variable to a space-separated list of GitHub user names.

```bash
GITHUB_USERS="user1 user2"
```

### 2. Specify the `-user` Option

You can also specify the `-user` option when you run the `show_bundle` and `install_bundle` commands. 

Show all bundles maintained by the GitHub user, `user1`:

```console
show_bundle -all -user user1
```

Install a bundle maintained by the GitHub user, `user1`:

```console
install_bundle -download -user user1 padogrid-hazelcast-3-cluster-app-mycluster-myapp
```

## Bundle Naming Conventions

To properly add your bundle repos to the bundle catalog service, you must follow the naming conventions shown below.

### Repo Name

Each bundle must be in their own repo. The repo name must begin with the prefix **`padogrid-`** followed by the product name and a hyphen in all lower case. 

```console
padogrid-<product_name>-<version>-<types>-<names>
```

where

- `<product-name>` must be `gemfire`, `geode`, `hazelcast`, or `jet`. This is required.

- `<version>` - Product version. It can be a major, minor, full version or combo number. For example, `1`, `1.12`, `1.12.0`, `3n4`, `3.12n4.0`, `3.12n4.0n4.1` etc. Use the letter `n` if the bundle runs on multiple versions. If a major version is used then it is assumed that the bundle runs on all minor versions. Similarly, if a minor version is used then it is assumed that that the bundle runs on all update versions.

- `<types>` is a hyphen separated list of supported component types, i.e., `cluster`, app`, `docker`, `k8s`, `pod`, , etc. Except for `cluster`, list them in the alphanumerical order. If the bundle contains a cluster then `cluster` must be the first type. 

- `<names>` is a hyphen separated list of the names of the components included in the bundle. List them in the same order as the component types, i.e., the cluster names come before the app names and the app names come before the docker names, and etc.

### Repo Name Examples

#### Example 1

```console
padogrid-geode-1-cluster-app-ln-ny-perf_test_wan
```

- **padogrid-geode-1-** cluster-app-ln-ny-perf_test_wan
  - Geode version 1.x bundle
- padogrid-geode-1- **cluster-app-** ln-ny-perf_test_wan
  - Cluster and app component types
- padogrid-geode-1-cluster-app- **ln-ny-** perf_test_wan
  - Two (2) clusters named, `ln` and `ny`
- padogrid-geode-1-cluster-app-ln-ny- **perf_test_wan**
  - An app named, `perf_test_wan`

Note that, in this example, **padogrid-geode-** must be in lower case and is mandatory. If it is not supplied then the bundle will not install.

To install this bundle maintained by the GitHub user `user1`, you run the following:

```console
install_bundle -user user1 padogrid-geode-1-cluster-app-ln-ny-perf_test_wan
```

### Example 2

```console
padogrid-hazelcast-3-cluster-app-dbsched-pado_dbsched-perf_test_dbsched
```

- **padogrid-hazelcast-3-** cluster-app-dbsched-pado_dbsched-perf_test_dbsched
  - Hazelcast IMDG version 3.x
- padogrid-hazelcast-3- **cluster-app-** dbsched-pado_dbsched-perf_test_dbsched
  - Cluster and app component types
- padogrid-hazelcast-3-cluster-app- **dbsched-** pado_dbsched-perf_test_dbsched
  - A cluster named, `dbsched`
- padogrid-hazelcast-3-cluster-app-dbsched-pado_dbsched- **perf_test_dbsched**
  - An app named, `perf_test_dbsched`

Note that, in this example, **padogrid-hazelcast-** must be in lower case and is mandatory. If it is not supplied then the bundle will not install.

To install this bundle maintained by the GitHub user `user1`, you run the following:

```console
install_bundle -user user1 padogrid-hazelcast-3-cluster-app-dbsched-pado_dbsched-perf_test_dbsched
```

---

**[◀️ Understanding Bundles](Understanding-Bundles) :link: [PadoGrid Addon Jars ▶️](PadoGrid-Addon-Jars)**