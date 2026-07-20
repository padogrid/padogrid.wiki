![PadoGrid](https://github.com/padogrid/padogrid/raw/develop/images/padogrid-3d-16x16.png) [*PadoGrid*](https://github.com/padogrid) | [*Catalogs*](https://github.com/padogrid/catalog-bundles/blob/master/all-catalog.md) | [*Manual*](https://github.com/padogrid/padogrid/wiki) | [*FAQ*](https://github.com/padogrid/padogrid/wiki/faq) | [*Releases*](https://github.com/padogrid/padogrid/releases) | [*Templates*](https://github.com/padogrid/padogrid/wiki/Using-Bundle-Templates) | [*Pods*](https://github.com/padogrid/padogrid/wiki/Understanding-Padogrid-Pods) | [*Kubernetes*](https://github.com/padogrid/padogrid/wiki/Kubernetes) | [*Docker*](https://github.com/padogrid/padogrid/wiki/Docker) | [*Apps*](https://github.com/padogrid/padogrid/wiki/Apps) | [*Quick Start*](https://github.com/padogrid/padogrid/wiki/Quick-Start)

---

# FAQ

*The FAQ section aims to provide a comprensive collection of PadoGrid Q&As including a series of topics on how to build distributed systems using PadoGrid.*

## General Questions

1. [Can I use PadoGrid for products other than its supported products?](faq-Can-I-use-PadoGrid-for-products-other-than-its-supported-products)
1. [Is **Pado** compatible with Geode 1.x and GemFire 9.x?](faq-Is-Pado-compatible-with-Geode-1-and-GemFire-9)
1. [Is PadoGrid **`perf_test`** available for all products?](faq-Is-PadoGrid-perf_test-available-for-all-products)
1. [Can I use PadoGrid to conduct product **benchmark tests**?](faq-Can-I-use-PadoGrid-to-conduct-product-benchmark-tests)

## How To's

1. [Can I start/stop **multiple clusters** using a single command in PadoGrid?](faq-Can-I-start-multiple-clusters-using-a-single-command-in-PadoGrid)
1. [How do I safely **delete PadoGrid components** like workspaces and clusters?](faq-How-do-I-safely-delete-PadoGrid-components-like-workspaces-and-clusters)
1. [How do I use **PadoDesktop** to monitor Geode/GemFire?](faq-How-do-I-use-PadoDesktop-to-monitor-GemFire)
1. [How do I **stop/kill all cluster processes** started by PadoGrid?](faq-How-do-I-stop-all-cluster-processes-started-by-PadoGrid)
1. [My workspace does not work with a newer version of PadoGrid. How do I **migrate to the new version**?](faq-My-workspace-does-not-work-with-a-newer-version-of-PadoGrid)
1. [How to **install Redis** in PadoGrid?](faq-How-to-install-Redis-in-PadoGrid)
1. [How to install all PadoGrid online bundles with a single command?](faq-How-to-install-all-PadoGrid-online-bundles-with-a-single-command)
1. [How to run **Hadoop-free Spark** in PadoGrid? I want to include my own Hadoop.](faq-How-to-run-Hadoop-free-Spark-in-PadoGrid)
1. [On Windows 10 WSL, **PadoGrid auto-completion** is extremely slow. How do I fix this?](faq-On-Windows-10-WSL-PadoGrid-auto-completion-is-extremely-slow)
1. [Is there a way to try out all of the PadoGrid supported products at once without manually verifying port conflicts?](faq-Is-there-a-way-to-try-out-all-of-the-supported-products-at-once)
1. [How do I setup **multi-tenant** PadoGrid workspaces?](faq-How-do-I-setup-multi-tenant-PadoGrid-workspaces)
1. [In my environment, PadoGrid bash auto-completion prepends `\` to environment variables. How do I fix this?](faq-PadoGrid-bash-auto-completion-prepends-backslash-to-environment-variables)
1. [How do I install **Miniconda3** in PadoGrid environment?](faq-How-do-I-install-Miniconda3-in-PadoGrid-environment)
1. [How do I integrate **RStudio Server** with PadoGrid?](faq-how-do-I-integrate-RStudio-Server-with-PadoGrid)

## Error Messages

1. [I'm getting the PadoGrid error message, **"ERROR: This bundle requires the following product version(s) configured for the workspace."**](faq-This-bundle-requires-the-following-product-version)
1. [I'm getting **"Exception in thread "main" java.lang.NoClassDefFoundError: org/redisson/config/Config"** when I run PadoGrid `perf_test` for Redis.](faq-NoClassDefFoundError-org-redisson-config-Config) 
1. [I'm getting **"java.lang.ClassNotFoundException: org.apache.log4j.spi.Filter"** when I run Spark in PadoGrid.](faq-Spark-ClassNotFoundException-org-apache-log4j-spi-Filter)
1. [When I start a PadoGrid Vagrant VM based cluster, I get **"WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!"**.](faq-WARNING-REMOTE-HOST-IDENTIFICATION-HAS-CHANGED)
1. [When I install a PadoGrid bundle, I get **"ERROR: This bundle requires the following product version(s) configured for the workspace."**](faq-ERROR-This-bundle-requires-the-following-product-versions-configured-for-the-workspace)
1. [When I run a cluster installed from a PadoGrid bundle, I get an exception, **"Exception in thread "main" java.lang.IncompatibleClassChangeError: Implementing class"**.](faq-bundle-java-lang-IncompatibleClassChangeError)
1. [I'm getting **java.lang.NoSuchFieldError: LEADER_CHANGE_SCHEMA_HIGHEST_VERSION** exception in the Confluent server log files during PadoGrid Kafka cluster startup.](faq-java-lang-NoSuchFieldError-LEADER_CHANGE_SCHEMA_HIGHEST_VERSION)

## Hazelcast

1. [I'm getting **"Unknown protocol: CP2"** exceptions in the Hazelcast member log files when I run a client.](faq-Unknown-protocol-CP2-exceptions-in-the-Hazelcast-member-log-files-when-I-run-a-client)

## Mosquitto

1. [I'm gettng "Exception in thread "main" java.lang.ClassCastException: **class org.bouncycastle.asn1.pkcs.PrivateKeyInfo cannot be cast to class org.bouncycastle.openssl.PEMKeyPair"**.](faq-PEMKeyPair)

## Linux

1. [On Linux, how do I fix **"java.lang.OutOfMemoryError : unable to create new native Thread"**?](faq-On-Linux-how-do-I-fix-java.lang.OutOfMemoryError-unable-to-create-new-native-Thread)
1. [I'm using PadoGrid container. How do I cache **Git password/access token**?](faq-How-do-I-cache-git-password-in-PadoGrid-container)
1. [How to enable **X11 forwarding** to display HazelcastDesktop and PadoDesktop?](faq-How-to-enable-X11-forwarding-to-display-HazelcastDesktop-and-PadoDesktop)
1. [How to enable **X11 forwarding** to display HazelcastDesktop and PadoDesktop?](faq-How-to-enable-X11-forwarding-to-display-HazelcastDesktop-and-PadoDesktop)
1. [I'm getting the **".../libawt_xawt.so: libXi.so.6: cannot open shared object file"** exception in the desktop log file when I tried to run the `desktop` app on Linux.](faq-libawt_xawt.so-error)

---

![PadoGrid](https://github.com/padogrid/padogrid/raw/develop/images/padogrid-3d-16x16.png) [*PadoGrid*](https://github.com/padogrid) | [*Catalogs*](https://github.com/padogrid/catalog-bundles/blob/master/all-catalog.md) | [*Manual*](https://github.com/padogrid/padogrid/wiki) | [*FAQ*](https://github.com/padogrid/padogrid/wiki/faq) | [*Releases*](https://github.com/padogrid/padogrid/releases) | [*Templates*](https://github.com/padogrid/padogrid/wiki/Using-Bundle-Templates) | [*Pods*](https://github.com/padogrid/padogrid/wiki/Understanding-Padogrid-Pods) | [*Kubernetes*](https://github.com/padogrid/padogrid/wiki/Kubernetes) | [*Docker*](https://github.com/padogrid/padogrid/wiki/Docker) | [*Apps*](https://github.com/padogrid/padogrid/wiki/Apps) | [*Quick Start*](https://github.com/padogrid/padogrid/wiki/Quick-Start)
