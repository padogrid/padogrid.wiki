**[◀️  VS Code](VS-Code) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH) :link: [Hazelcast CLASSPATH ▶️](Hazelcast-CLASSPATH) :link: [SnappyData CLASSPATH ▶️](SnappyData-CLASSPATH) :link: [Coherence CLASSPATH ▶️](Coherence-CLASSPATH) :link: [Hadoop CLASSPATH ▶️](Hadoop-CLASSPATH) :link: [Kafka CLASSPATH ▶️](Kafka-CLASSPATH) :link: [Spark CLASSPATH ▶️](Spark-CLASSPATH)**

---

Working with Kryo can be error prone when you have many domain classes. For data grid products, for example, you are left with the task of manually and individually registering each class by assigning a unique ID. Even with a few domain classes, this can quickly become a time consuming and error pone task.

To alleviate this problem, PadoGrid includes the `t_generate_kryo_serializer` command that generates a `KryoSerializer` class for the specified Java package where your domain classes are located. It automatically and optimally registers all the classes found in the specified package. This is done by assigning the specified type ID to the serializer and reserving a single byte to uniquely identify the domain classes found in the specified package. The class ID begins from 0x00 and reserves 0xFF for undefined classes allowing up to 255 classes per package. If you have more than 255 domain classes in a package, then you must split them into smaller packages with not more than 255 classes.

If `KryoSerialzer` already exists in the package and new classes are added in the package since `KryoSerialzer` is last created, then `t_generate_kryo_serializer` appends the new classes to the existing `KryoSerializer` class by incrementing the last class ID. This ensures the preservance of the existing class IDs.

Once a `KryoSerializer` class is generated, instead of registering each domain class, you would simply register the `KryoSerializer` class in the data grid as follows.

### Geode/GemFire `cache.xml`:

```xml
<cache>
...
    <serialization-registration>
        <serializer>
            <class-name>org.apache.geode.demo.nw.data.avro.KryoSerializer</class-name>
        </serializer>
    </serialization-registration>
...
</cache>
```

### Hazelcast `hazelcast.xml`:

```xml
<hazelcast>
...
       <serialization>
             <serializers>
                  <global-serializer override-java-serialization="true">
                  org.hazelcast.demo.nw.data.avro.KryoSerializer
                  </global-serializer>
             </serializers>
        </serialization>
...
</hazelcast>
```

## References

The following bundles provide step-by-step instructions for generating Avro and Kryo classes using PadoGrid code generators.

1. Geode/GemFire Kryo/Avro Code Generator, https://github.com/padogrid/bundle-geode-1-app-kryo_codegen.
2. Hazelcast Kryo/Avro Code Generator, https://github.com/padogrid/bundle-hazelcast-4n5-app-kryo_codegen.

---

**[◀️  VS Code](VS-Code) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH) :link: [Hazelcast CLASSPATH ▶️](Hazelcast-CLASSPATH) :link: [SnappyData CLASSPATH ▶️](SnappyData-CLASSPATH) :link: [Coherence CLASSPATH ▶️](Coherence-CLASSPATH) :link: [Hadoop CLASSPATH ▶️](Hadoop-CLASSPATH) :link: [Kafka CLASSPATH ▶️](Kafka-CLASSPATH) :link: [Spark CLASSPATH ▶️](Spark-CLASSPATH)**
