**[◀️ Understanding Bundles](Understanding-Bundles) :link: [Using Bundle Templates ▶️](Using-Bundle-Templates)**

---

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
install_bundle -download -user user1 bundle-hazelcast-3-app-myapp-cluster-mycluster
```

## Bundle Naming Conventions

To properly add your bundle repos to the bundle catalog service, you must follow the naming conventions shown below.

### Repo Name

Each bundle must be in their own repo. The repo name must begin with the prefix **`bundle-`** followed by the product name and a hyphen in all lower case. 

```console
bundle-<product_name>-<version>-<type>-<names>-<type>-<names>...
```

where

- `<product-name>` must be `gemfire`, `geode`, `hazelcast`, `jet`, `snappydata`, or `computedb`. This is required.

- `<version>` - Product version. It can be a major, minor, full version or combo number. For example, `1`, `1.12`, `1.12.0`, `3n4`, `3.12n4.0`, `3.12n4.0n4.1` etc. Use the letter `n` if the bundle runs on multiple versions. If a major version is used then it is assumed that the bundle runs on all minor versions. Similarly, if a minor version is used then it is assumed that that the bundle runs on all update versions.

- `<type>` is a component type. PadoGrid supported component types are `app`, `cluster`, `docker`, `k8s`, and `pod`. You can also include your own types as needed. Component types should be listed in the alphanumerical order, i.e., `app` comes before `cluster`, `cluster` comes before `docker`, and etc.

- `<names>` is a hyphen separated list of the names of the component type included in the bundle. Names should not include hyphens. Use underscore to separate words if lower case is used. Names can be in mixed case.

### Repo Name Examples

#### Example 1

```console
bundle-geode-1-app-perf_test_wan-cluster-ln-ny
```

- **bundle-geode-1-** app-perf_test_wan-cluster-ln-ny
  - Geode version 1.x bundle
- bundle-geode-1- **app-perf_test_wan-** cluster-ln-ny
  - An app named, `perf_test_wan`
- bundle-geode-1-app-perf_test_wan- **cluster-ln-ny**
  - Two (2) clusters named, `ln` and `ny`

To install this bundle maintained by the GitHub user, `user1`, you run the following:

```console
install_bundle -user user1 bundle-geode-1-app-perf_test_wan-cluster-ln-ny
```

#### Example 2

```console
bundle-hazelcast-3-app-pado_dbsched-perf_test_dbsched-cluster-dbsched
```

- **bundle-hazelcast-3-** app-pado_dbsched-perf_test_dbsched-cluster-dbsched
  - Hazelcast IMDG version 3.x
- bundle-hazelcast-3- **app-pado_dbsched-perf_test_dbsched-** cluster-dbsched
  - Two (2) apps named, `pado_dbsched` and `perf_test_dbsched`
- bundle-hazelcast-3-app-pado_dbsched-perf_test_dbsched- **cluster-dbsched**
  - A cluster named, `dbsched`

To install this bundle maintained by the GitHub user, `user1`, you run the following:

```console
install_bundle -user user1 bundle-hazelcast-3-app-pado_dbsched-perf_test_dbsched-cluster-dbsched
```

---

**[◀️ Understanding Bundles](Understanding-Bundles) :link: [Using Bundle Templates ▶️](Using-Bundle-Templates)**
