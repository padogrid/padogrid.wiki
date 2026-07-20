## Can I use PadoGrid for products other than its supported products?

**Yes. You can use PadoGrid for any products.** Although PadoGrid is tailored to its supported data grid products, it is completely independent of any products.

### Workspaces

If you want to use PadoGrid without any product dependencies, then simply create a workspace without specifying the `-product` option. 

Example:

```bash
create_workspace -name myworkspace
```

### Bundles

For creating a bundle repo that has no product dependencies, prefix the repo name with *bundle-none-*. Bundle repos should be created using the [PadoGrid bundle templates](Using-Bundle-Templates). For `none` bundles, select the `none` template from PadoGrid GitHub. 

PadoGrid defines `none` products as zero or more products. This means you can you can use PadoGrid for any products (zero or more) regardless they are supported by PadoGrid. (Note that when you select the `none` template, it automatically sets `none=1` in the `required_products.txt` in the bundle workspace directory.)

Example:

```console
install_bundle -user <git-user-account-name> -checkout bundle-none-myworkspace
switch_workspace bundle-none-myworkspace
cat required_products.txt
```

Output:

```console
#
# PadoGrid bundle environment. This bundle requires the product versions listed below.
# Note that the required product versions listed in the file override the product
# versions that make up the bundle name.
#
# Specify ony the version number parts that are required. For example, if the bundle
# can be run on all versions of Geode 1.x.x, then specify 1 only. If it applies to
# 1.1.x, then 1.1. If the bundle applies to multiple specific versions, then list them
# comma-separated. For example, the following applies to Geode 1.12.2 and 1.13.x
#
# geode=1.12.2,1.13.x
#
# To deemphasize products, i.e., product not required, requires multiple products, etc.,
# then set none=1.
#

none=1
#coherence=
#gemfire=
#geode=
#hadoop=
#hazelcast=
#hazelcast-enterprise=
#jet=
#jet-enterprise=
#kafka=
#mosquitto=
#pado=
#redis=
#snappydata=
#spark=
```
