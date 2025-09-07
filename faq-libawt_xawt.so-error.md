## faq How to fix libawt_xawt.so error when running PadoGrid/GemFire/Hazelcast Deskop?

### I'm getting the following error in the desktop log file when I tried to run the `desktop` app on Linux. 

```console
Exception in thread "main" java.lang.UnsatisfiedLinkError: /home/dpark/Padogrid/products/jdk-24.0.2/lib/libawt_xawt.so: libXi.so.6: cannot open shared object file: No such file or directory
        at java.base/jdk.internal.loader.NativeLibraries.load(Native Method)
        at java.base/jdk.internal.loader.NativeLibraries$NativeLibraryImpl.open(NativeLibraries.java:321)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:187)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:129)
        at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2245)
        at java.base/java.lang.Runtime.load0(Runtime.java:767)
        at java.base/java.lang.System.load(System.java:1624)
        at java.base/jdk.internal.loader.NativeLibraries.load(Native Method)
        at java.base/jdk.internal.loader.NativeLibraries$NativeLibraryImpl.open(NativeLibraries.java:321)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:187)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:129)
        at java.base/jdk.internal.loader.NativeLibraries.findFromPaths(NativeLibraries.java:249)
        at java.base/jdk.internal.loader.NativeLibraries.loadLibrary(NativeLibraries.java:239)
        at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2254)
        at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:822)
        at java.base/java.lang.System.loadLibrary(System.java:1663)
        at java.desktop/java.awt.Toolkit.loadLibraries(Toolkit.java:1293)
        at java.desktop/java.awt.Toolkit.initStatic(Toolkit.java:1318)
        at java.desktop/java.awt.Toolkit.<clinit>(Toolkit.java:1299)
        at java.desktop/java.awt.Component.<clinit>(Component.java:614)
```

To fix this error, install the following packages.

Ubuntu:

```bash
sudo apt update
sudo apt install libxrender1 libxtst6 libxi6
```

RedHat:

```bash
sudo yum update
sudo yum install libXext.x86_64 libXrender.x86_64 libXtst.x86_64
```
