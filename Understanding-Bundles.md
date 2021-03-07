**[◀️ Running Apps](Running-Apps) :link: [User Bundle Repos ▶️](User-Bundle-Repos)**

---

If you want to share your workspace configuration with other users then you can create a bundle that includes the required artifacts using the `create_bundle` command. The created bundle can then be installed by other users by executing the `install_bundle` command. A bundle is essentially an archive file (tarball) that preserves all the required artifacts for reinstating the exact workspace environment that you captured at the time of bundle creation. You can think of it as a workspace snapshot. 

The [PadoGrid repos](https://github.com/padogrid?tab=repositories) provide bundles with preconfigured apps, clusters, dockers, Kubernetes, and pods that are readily runnable in your PadoGrid workspace environment. You can use the `install_bundle` command to quickly download, install, and run these bundles in a matter of seconds. For example, the following installs the bundle that includes scripts for creating a split-brain environment for testing and troubleshooting Hazelcast clusters.

```console
# List all product bundles
show_bundle -all

# List the available bundles with short descriptions
show_bundle -header

# View the current workspace product bundle catalog in the browser
show_bundle -catalog

# View bundle instructions in the browser
show_bundle bundle-hazelcast-3-app-perf_test_sb-cluster-sb

# Install bundle
install_bundle -download bundle-hazelcast-3-app-perf_test_sb-cluster-sb
```
The `-workspace` option checks out the bundle repo in the form of a workspace in which you can make changes to your bundle, test and check in. Note that to check in, you would need write permissions to the bundle repo. This option is particularly useful if you are maintaining your own bundles. PadoGrid supports any user's public and private repos. Please see the subsequent sections for details.

```consle
# Checkout bundle as workspace using the 'default' name, i.e., bundle name, as the workspace name.
# This creates the new workspace named, 'bundle-hazelcast-3-app-perf_test_sb-cluster-sb', if
# it does not exist.
install_bundle -download -workspace default bundle-hazelcast-3-app-perf_test_sb-cluster-sb

# Checkout bundle as workspace using the specified name, i.e., 'mybundle' as the workspace name.
# This creates a new workspace named, 'mybundle', if it does not exist.
install_bundle -download -workspace mybundle bundle-hazelcast-3-app-perf_test_sb-cluster-sb
```

Please see the usage by running one of the following:

```console
# Display man page
man show_bundle
man install_bundle

# Display help (same info as man page)
show_bundle -?
install_bundle -?
```

[Go To Bundle Catalogs](Bundle-Catalogs)

---

**[◀️ Running Apps](Running-Apps) :link: [User Bundle Repos ▶️](User-Bundle-Repos)**
