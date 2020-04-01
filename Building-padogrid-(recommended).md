If you want to generate man pages then execute `build_dist`.sh. **This is the recommended way to build PadoGrid.**

```console
chmod 755 build_dist.sh
./build_dist.sh
```

You can also execute `mvn` as follows but it will not include man pages.

```console
mvn install
```