## Motivation

Pravega streams store sequences of bytes and pravega does not validate the information in these events. However, applications typically require encoding this information in a structured format. And as the business needs change, this structure may also need to change/evolve to handle new requirements. 

To handle this, applications would want to use serialization systems that support schemas and allow for evolution of schemas. With schemas, they can define the structure of the data in an event while ensuring that both upstream and downstream applications use the correct structure. And over time, evolve this schema to incorporate new business requirements. Without a schema evolution support, if the upstream writers were updated to publish newer structures of data, it may break downstream readers if they were running with an older version of the data. 

When schemas are allowed to change in compatible fashion then downstream applications continue to consume data without worrying about breaking because of unexpected changes to structures. 
 
In the absence of schema management support from streaming storage layer, applications have to build an out of band coordination mechanism for potentially exchanging and evolving schemas for the data in the stream. Given that schema management is a common requirement of applications working with streams, it is desirable to perform it at the Streaming Storage layer.

With schema management supported by storage layer, all applications relying on the streaming storage can benefit from it. A common schema management can additionally enforce schema evolution strategies and prevent events with incompatible schemas to be written by the upstream applications, consequently simplifying the application development for stream processing and allowing for reduced coordination across teams.

## Schema Management and Application Use Cases:
Let us take time to formally define a few concepts that will be meaningful while talking about schema management. 
Schema: declaration of the structure of the data in a formal language. 

Schema Evolution: Schema evolution is simply changing the schema used in a stream. Serialization systems that support schema evolution allow using different schemas during writes and reads. 

Compatibility: Two schemas are said to be compatible if data written using one schema can be read using another schema. 
Schema Version: As schemas are evolved for a message type it is captured as a chronological history of schemas. Each schema is uniquely identified by a monotonically increasing version number. 
Backward Compatibility: For two schemas S1 and S2 where S1 had lower version than S2, S1 is backward compatible with S2 if data written using S1 can be read using S2.
Forward Compatibility: For two schemas S1 and S2 where S1 had lower version than S2, S1 is forward compatible with S2 if data written using S2 can be read using S1.

It is important to note that Schema evolution and compatibility are generic concepts and not specific or limited to a particular serialization system. Serialization systems that allow schema evolution do not inherently attach a version to the schema. A version is logical property we apply to a schema when it is part of an ordered group of schemas for a message type. 

Compatibility by definition is ability to read data using a different schema than the one that was used to write it. The direction of compatibility is applicable in the context of an order of evolution. There is no universal compatibility rules for all serialization formats. For example, the rules for compatibility for avro will be different from rules for compatibility for protobuf. However, compatibility and evolution are generic concepts that are applicable to all serialization systems that require a schema and support schema evolution. 

It is important to call out that we want to build a schema management layer that does not tie itself to any single schema format. Any subsequent discussion about these concepts should be taken with that view. 

### Schema Management using a central service
For schema management we propose to build a centralized registry service, called schema registry service, that is single source of truth about schemas of data stored in a pravega stream. It will group schemas for the data in a stream, and apply an order and enforce compatibility checks as schemas are evolved. 

The service will provide logical groups where different schemas for data in a stream will be stored. The schema group logically maps to a pravega stream and stores a versioned history of schemas as they are evolved. It will assign versions to each schema in the group to uniquely identify the schema and its order in the group. The registry service will provide an interface, a REST endpoint, for storing and retrieving schemas for each group.

Schema evolution for the group will will be subjected to compatibility checks based on chosen strategy. 
The strategy could be any of forward compatibility, backward compatibility, both or none. The service would accept only those schemas in a group that comply with the chosen compatibility strategy. The accepted schemas will become part of a versioned history and will be assigned unique reference identifiers called schema versions. 

So far, we have described a way to store, evolve and access schemas. These can be accessed by anyone interested in knowing the structure of data in the group. Since the data in a stream can evolve, there could be different events written with different schemas or structures. Applications could benefit if there was a way to tag the data written into a stream with the schema with which it was written. 

For this, the registry service will be complimented with a registry client. This registry client can be used to encode schema information with the payload by referencing the schema with the schema version. During write phase, the registry client will encode writer schema version along with the payload. During read phase, the registry client will resolve schema version to actual schema by querying the registry service. Including schema versions instead of actual schemas has advantages of reduced payload size while accruing benefits of sharing schema with downstream applications. 

As mentioned earlier, the benefits sharing schema with downstream applications is not limited to formats like avro where reader requires the writer schema for deserialization. Enabling applications with the knowledge of the exact schema with which the data was written for all serialization formats can greatly simplify working with and building streaming data pipelines.

### Using Pravega With Schema Registry
Pravega will continue to be decoupled from serialization format and only deal with raw bytes. Schema registry is a new complimentary service which can be deployed to benefit applications working with data in pravega streams. The management of schema via schema registry is optional and applications can continue to use pravega streams without using schema management provided by a central service.

Users can choose to use pravega any of the three following modes:
1.	Existing way: no schema registry. 
2.	Register and evolve schemas in registry but do not use registry client while writing data
3.	Register schemas in the registry and use registry client to encode schema Id with payload

Because pravega stream can work in any of the three modes, the applications have the flexibility to choose the level of support it wants from the registry. 

Different types of application use cases can benefit from different level of integration with the registry. We will try to classify applications and describe how they could benefit from the registry. 

### Applications
Generally, applications are authored to include a specific schema (or corresponding generated classes) in the code. Reader applications of this ilk typically employ a schema on read technique to interpret the data from the stream as specific structure objects. With compatible evolution of schemas, these applications can continue to work even as they encounter messages encoded with different schemas. 
There are another class of applications that are authored without any specific schema (or corresponding generated classes) and can work by knowing the schema at the time of data processing. 

To broadly understand the use case, we will classify applications into two broad categories. 
1. Applications with implicit knowledge of structure of data they work with by having the schema embedded in the code. These are your typical applications that are compiled with specific schemas (or corresponding generated classes) and their business logic is tightly coupled with a specific structure in which they want to process the data. 
2. Applications that do include specific schemas at compile time. They dynamically react to data they need to process. Examples of such applications would include SQL query application over streaming data. The application may not be hard coded with a schema but will request the registry service for a compatible schema that it can use to write and read data into the stream using SQL commands. 

The first category of applications can benefit from sharing of schema via the registry service for formats like avro where the schema is required for deserialization. Other serialization formats do not necessarily benefit from sharing the exact writer schema. However, they can still benefit from storing and using the registry service to evolve schemas in a compatible fashion so that downstream applications can continue to work without worrying about incompatibility. 
This also allows downstream and upstream applications to be highly decoupled translating to lesser coordination between different teams and this faster development cycles and higher productivity. 

The second category of applications benefit greatly from the presence of a central store for schemas that describe the data within a stream. Depending on applications, some could fetch a specific schema from the registry service and use schema on read technique; while others may want to fetch exact writer schema for each data that they process. These applications can process data in a stream by applying the structure described in the schema on the data that they read at the runtime by dynamically assessing the schema corresponding to the event. This structured data can then be used to perform any meaningful business processing of the data. 

For streams where they may want or require the writer schema, they could use the registry client which would encode the schema version with the serialized data. 
But others that may want to know the exact structure, they could still use the registry service without using the registry client. 

A schema registry service and client combine to enable all such applications by facilitating making write time schemas available with downstream applications and with enforcement of compatibility during schema evolution guarantees that these applications will not break even as schemas are evolved. 

Let us take a concrete example application – imagine an SQL application that provides tabular views of data in pravega streams which is configured with pravega cluster and registry. They would want the view data in the stream in a tabular form, thus assume a fixed structure for all events as they are deserialized. 

Users could simply express their SQL queries as follows.
```
CREATE STREAM sensorData WITH (PRAVEGA-STREAM='scope/sensorDataStream'); 
SELECT * FROM sensorData;
```

The application would contact the registry service to retrieve a registered (typically latest) schema and using its structure, it would apply schema on read on all events in the stream to give tabular views could of the streaming data.
Take another example, this time imagine an indexing application that wants to index each event in the stream individually by using the exact structure of the data used for writing it. While indexing event, this search application would retrieve the write time schema from the registry and apply that structure on the event and create a document with all the fields in the event and index it with a search engine.  

Such applications are made possible by managing schemas at a central location in the registry service. Without the central schema management layer, the schemas would have to be shared out of band or in ad hoc manner and each application developer would invent their own mechanisms. 

## Schema Registry Service Design:

Applications will register a stream with a chosen compatibility policy with the _Schema_Registry_Service_. Compatibility policy tells the registry service which kind of changes to the schema are allowed and which are disallowed. 

Applications that wish to use schema registry will instantiate pravega writers and readers with schema registry client. This can be instantiated in two modes – 1. Encode schema version with data 2. Do not encode schema version with data. 
Schema registry client will take care of all communication with the registry service. When an application chooses a schema to work with, a call to the registry service would be made that would either implicitly register the client's schema or retrieve the version if the said schema was already registered.

The registry service will offer multiple types of compatibility like backward, forward, bi-directional, disabled, and allow-all. Based on the chosen compatibility setting, new schemas will be checked against potentially all existing schemas for compatibility.

It is important to call out that these compatibility settings are not serialization format specific. Hence, schema registry is designed to be generic and extendible and be able to support multiple serialization systems. 

Typically, users would prefer a serialization system that supports describing the structure of data in a formal language and allows them to evolve the schema. The popular choices are Avro, Protobuf, Thrift. The new schema registry will aim to provide compatibility validation for popular serialization formats, while at the same time, it will be designed to be plugged with custom schema validation code for any custom serialization system too.


#### Design Goals:

- Provide a centralized service for storing and retrieving schemas.
- Assign and store versioned history for schemas for a stream.
- Allow evolution of schema and accept or reject new schemas based on chosen compatibility settings by validating against existing versions.
- Support multiple schema types like Avro, Protobuf, thrift and even custom schema formats such that Schema Registry is fully pluggable.
- Allow each schema owners to choose compatibility strategy.
- Modify pravega clients to be instantiated with specific schemas.
- Provide Serializers that handle schema storage and retrieval from the registry. They also include schema version information along with the serialized data.

Non-goals:

- No validation of schema on the data path after client initialization and data ingest starts.

## Architecture

Schema registry will be distributed and backed by durably storing its metadata in pravega tables and pravega streams. We can go with a single leader Registry instance or we could rely on distributed updates to schema metadata while relying on optimistic concurrency updates of schema.
The leader election could be facilitated by zookeeper, which is already present in pravega cluster. 
The proposal is to not have a single leader but have each registry service instance be stateless with all state in the durable storage (i.e. pravega streams). 
The writers and readers will continue to write and read raw bytes into pravega segments. Schema registry will outside of data path and writers and readers can communicate with it during initialization and/or whenever they encounter a new schema that they have not seen before.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/architecture.png)

## APIs:
Following are the logical APIs exposed by the schema registry. They are representational and not necessarily actual. The actual APIs will be defined in REST. 

```
 interface RegistryClient {
    void addGroup(String groupId, SchemaType type, boolean encodeHeader, Compatibility compatibility);
    
    GroupProp getGroupProperties(String groupId);

    void updateCompatibility(String groupId, Compatibility compatibility);

    VersionInfo addSchemaIfAbsent(String groupId, @Nullable String subgroupId, SchemaInfo schema);

    VersionInfo addSchemaIfAbsent(String groupId, @Nullable String subgroupId, SchemaInfo schema, Compatibility compatibility);

    EncodingId addSchemaIfAbsent(String groupId, @Nullable String subgroupId, SchemaInfo schema, CompressionType compressionType);

    EncodingId addSchemaIfAbsent(String groupId, @Nullable String subgroupId, SchemaInfo schema, Compatibility compatibility, CompressionType compressionType);
    
    SchemaInfo getSchema(String groupId, @Nullable String subgroupId, VersionInfo version);
    
    EncodingInfo getSchema(String groupId, EncodingId encodingId);

    SchemaWithVersion getLatestSchema(String groupId, @Nullable String subgroupId);

    public List<SchemaWithVersion> getAllSchemas(String groupName, @Nullable String subgroupId);

    VersionInfo getSchemaVersion(String groupId, @Nullable String subgroupId, SchemaInfo schema);
    
    EncodingId getSchemaEncoding(String groupId, @Nullable String subgroupId, SchemaInfo schema, CompressionType compressionType);

    boolean checkCompatibility(String groupId, @Nullable String subgroupId, VersionInfo writeVersion, VersionInfo readVersion);

    boolean checkCompatibility(String groupId, @Nullable String subgroupId, SchemaInfo schema);
}
```
```
    class EncodingInfo {
        private final SchemaInfo schemaInfo;
        private final VersionInfo versionInfo;
        private final CompressionType compressionType;
    }

    class EncodingId {
        private final int id;
    }

    class VersionInfo {
        static final VersionInfo NON_EXISTANT = new VersionInfo(-1);
        private final int version;
    }
    
    class SchemaInfo {
        private final SchemaType schemaType;
        private final String customSchemaTypeName; // used for custom schematype
        private final byte[] schemaData;
        private final ImmutableMap<String, String> properties;
    }

    enum SchemaType {
        None,
        Avro,
        Protobuf,
        Thrift,
        Json,
        Custom
    }

    enum CompressionType {
        None,
        Snappy,
    }
```

Schema Registry will support multiple types of serialization systems. For data types like Avro, proto etc, the schema would be sent in binary or base64 encoded String. For custom schema type, the user needs to provide the schema in binary form. The custom schema format is not interpreted schema registry or its client.

#### SchemaInfo
SchemaInfo will have a schema type and schema data in binary form. It will also include a key/value properties map which will hold user defined keys and values and can be used for tagging the schema. 

#### VersionInfo
Version is a 32 bit counter. The version is used to uniquely identify a schema within a stream. So all schemas within a stream will be uniquely identified by a unique version. 

#### CompressionType and EncodingInfo
EncodingId is a 32 bit number. This is the identifier that uniquely identifies each combination of schema version number and compression type. After a schema is registered, whenever its version is requested with a compression type, the encoding id that uniquely identifies that pair is returned. 

#### Sub-grouping on EventType within a Stream:
To support scenarios like event sourcing, allowing multiple types of events to coexist within a stream suc that each of these are evolved independently, we propose a concept of sub grouping a stream into multiple `eventType` groups identified by unique subgroup name. Each sub-group will be the smallest unit where schemas are grouped, versioned and checked for compatibility. 
For streams that do not have any event class specified, a default stream level grouping will be used. 

So schemas are either evolved at stream level or at sub group, event Type, level. All Apis include an optional eventType parameters which identifies this subgroup within a stream.
Serializers and deserializers continue to write events with corresponding schema version. The event type information will always be included as an attribute in the schema properties. 

The notion of sub-grouping has implication for apps that want to use one specific schema for schema on read. They cannot deserialize all events with such a schema. In such cases, we can have a model for sub grouping as a qualifier to only process events of specific type while ignoring/skipping over events of other types. 
For example SQL apps can be authored to explicitly query for stream.subGroup instead of stream.

```CREATE STREAM sensorData WITH (PRAVEGA-STREAM='scope/sensorDataStream/heatSensors');```
A deserializer could be written that could "skip" events that are not for the subgroup heatsensors and only deserialize and give a view over heatsensor data.

#### Compatibility:
Compatibility can be defined as group level policy. The policy is applied at the time when new schema is added to the group. 
Pravega schema registry supports a range of compatibility policies that can be specified.  
Broadly they are :
1.  DISABLE_CHECK: Allow all schema changes without any compatibility check. The responsibility to manage compatibility is left to the schema owner out of band.
2. BACKWARD: Validate that new schema can be used to read data written using previous schema.
3. BACKWARD_TILL(x): Validate that new schema is backward compatible till specified schema version. 
4. BACKWARD_TRANSITIVE: Validate that new schema is backward compatible with all previous schemas in the group. 
5. FORWARD: Validate that previous schema can be used to read data written using newer schema.
6. FORWARD_TILL(x): Validate that new schema is backward compatible till specified schema version. 
7. FORWARD_TRANSITIVE: Validate that the new schema is forward compatible with all previous schemas in the group. 
8: BACKWARD_TILL(x)_AND_FORWARD_TILL(y): Validate for backward compatibility till version identified by x and for forward compatibility till version identified by y.
9. FULL: Validate against the latest schema that schema is compatible in both forward and backward direction with new schema. Old schema can be used to read data from new schema and new schema can be used to read data from old schema.
10. FULL_TRANSITIVE: Validate against all previous schemas for both forward and backward compatibility.
11. DISABLE_EVOLUTION: Disallow any schema evolution/modification.


## Schema Storage

Since Pravega is a highly scalable reliable and durable storage system. Schema Registry will be backed by the pravega as the underlying storage layer. However, we will keep the storage backend is pluggable which allows administrators to choose a different storage backend which could be another registry or store. 

For each stream, all schema versions and compatibility settings will be stored in a dedicated pravega revisioned stream segment as it supports conditional writes. However, this has a drawback of putting limits of 8 MiB on the size of each writes. In the event that schemas can be much larger than 8 MiB, they can be stored using byte stream apis into a new stream. We dont suppose a lot of schemas to be larger than 8 MiBs, so we wont proliferate the number of such streams being created.  

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/schema%20storage.png)

Indexing:
A common query on the registry would be finding if a schema already exists for the stream and finding its version. Another common query is to retrieve schema corresponding to a version. 

Typically we dont envison a large number of schemas per stream and it would be in order of hundreds. However, retrieving and comparing all schemas from a revisioned stream could be costly. As an optimization we will maintain multiple indexes in pravega tables for different queries. 

We will index schema fingerprints with their position in the revisioned segement. Fingerprint could be a 64 bit hash. A 64 bit hash will have very little probability of collisions as schemas are versioned per stream and there would be order hundreds of schemas. 

We will create another index of schema versions to position of schema data in the revisioned segment. 

The update to revisioned segment and pravega tables cannot be atomic. So we will perform a workflow that can be failed over in case of a crash. This workflow will first update the revisioned segment, and upon successful update, it would update the fingerprint and position in the pravega table. 

So the source of truth will always be revisioned segment while pravega table could lag behind in terms of updates. So any query will first look up in pravega tables, and if the schema information is not found in the table, then a look up in the revisioned segment starting from lastest position in the table will be performed. This has two advantages, firstly most queries will be served from the index which will be very fast and efficient. Secondly, for requests that cannot be served from table, the look up in revisioned segment will be limited to last few updates at the max, which will avoid scanning all records in the segemnt.  

We will also serialize compatibility settings with schema versions. Any new schema will be checked for compatibility against the latest compatibility setting. 

## Compatibility Checks

Schema Registry will perform schema compatibility checks while accepting changes to schemas. A new schema will only be added to the registry if it satisfies compatibility checks.  Schema Registry will contain CompatibilityCheckers for each schema format. This will be an interface and users can plug in compatibility checkers for their serialization systems. 

Compatibility checks are per group or sub-group, as schemas versions are scoped to a group. 

As Schema Registry receives the schema from a pravega client, it locates the Compatibility checker corresponding to the schema type and the registered compatibility level for the stream. It then applies the Compatibility checker on the new schema against existing schemas with selected strategy.

The exact rules for compatibility for different serialization systems may vary, and hence format specific checkers will be responsible for parsing and validating schemas. 

The compatibility policy is applied for each new schema that is registered with the service. The addShema api will allow schemas to specify the desired compatibility setting and this policy will be applied for validating the schema.  If a policy is not specified, a common group level policy will be enforced. 

To start with, we will only support Compatibility checker for Avro and Json. Going forward we will look to include compatibility checkers for popular schema formats like protobuf, thrift etc. 

In first implementation, allowed values for compatibility check strategy for formats other than avro and json will either be `None` or `Disabled`. 

There are two reasons for starting with Avro as the format with Compatibility checks. a) Avro is one of the most popular serialization formats. b) Avro has libraries to validate schemas for compatibility with support for multiple strategies namely &quot;CanRead&quot;, &quot;CanBeRead&quot; and &quot;MutualRead&quot;. These can be mapped to backward, forward and full strategies as listed above.
In future we will keep adding compatibility checkers for other popular formats. 
Let us take a few examples of how compatibility for different serialization systems can be specified for a stream:
```
Example 1:
SchemaType: Avro ; Compatibility: None
Registry will not allow the schema in the stream to change and all new schemas will be rejected. 

Example 2:
SchemaType: Avro ; Compatibility: Disabled
Registry will not enforce any compatibility check and all changes to the schemas will be accepted. 

Example 3:
SchemaType: protobuf; Compatibility: Disabled
Registry will not enforce any compatibility check and all changes to the schemas will be accepted. 

Example 4:
SchemaType: custom; Compatibility: None
Registry will not allow the schema in the stream to change and all new schemas will be rejected. 

Example 5:
SchemaType: protobuf; Compatibility: Backward
NotSupportedException  // hopefully we can support it in future

Example 6:
SchemaType: avro; Compatibility: Backward 
Check for backward compatibility with the latest schema.

Example 7:
SchemaType: avro; Compatibility: Full Transitive
Check for compatibility in both directions with all the previously stored schemas for this stream.
```

## Pravega Clients – Writers and Readers

Applications can use pravega streams in one of many modes:
1.	No schema management using registry service – This is same as existing way and schema registry is not mandated. 
2.	Use schema registry to store schemas but do not encode schema version identifiers with the stream data. Typical use case would be with serialization systems that do not require writer schema at the time of deserialization and applications that can work with schema on read technique with any compatible schema. Such applications can accrue benefits of central management of schema while they do not wish to include schema or its reference with the payload in the stream. 
3.	Schema management with Schema registry with registry client encoding schema identifier with serialized payload for downstream applications to access writer schemas should they wish to. This is absolutely essential for formats like avro. This is also useful for other formats where downstream application are interested in exact writer schema. 

Since `1` and `2` do not require any changes to the way data is encoded in the stream, there is no change in APIs used for writers and readers for instantiation, writes and reads. Respective create methods on ClientFactory for writers and readers will continue to be used to create pravega clients. 
To support use case `3` we have ensured to not require any changes to pravega client library. Currently, Pravega reader and writer clients require users to supply an implementation of Serializer interface. For registry client, we will provide an implementation of this `Serializer` interface called PravegaSerializer. 

This will used for applications that wish to use schema registry for use case `3`. This implementation hides away the complexity of communicating with schema registry. We will provide implementation for popular serialization formats like avro protobuf etc. It will also provide a pluggablility for support users can provide implementation for custom formats. 

We will next describe the interaction between schema registry client and service for the use case `3`. 
During writer/reader instantiation, PravegaSerializers will automatically contact schema registry with the supplied schema and schema registry with either register the initial schema or evolve the schema if it does not exist.

If the supplied schema already exists in the registry, then the schema registry performs compatibility validation with the latest schema before accepting or rejecting the schema.

Events written using a writer with schema will include schema version with serialized data. This will enable downstream readers to retrieve the schema and use it for deserialization.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/interaction.png)

## PravegaSerializers:

The PravegaSerializer will be instantiated with a schema registry Uri and a schema. This schema will be converted into bytes and sent to SchemaRegistry as a payload inside SchemaInfo. 
If they are instantiated with PravegaSerializers then they will automatically communicate with Schema Registry, otherwise it will continue as it does today.
 
Pravega serializer would embed this version number with every message. It will also maintain a cache of retrieved schemas with version ids. So writers will need to contact schema registry only once.

We will use following structure for encoding schema id with each serialized event. It will take up additional bytes per event. First byte will be the magic byte that describes the encoding format. Subsequent bytes will be used to encode the schema version. We have multiple options to encode the version. We could use protobuf's integer encoding to have varint encoding, whereby saving on some bytes. A simpler option could be to simply use 4 bytes, but the we dont envison schema versions within a stream to require a 2 billion key space. For all practical purposes 2 bytes may suffice as that gives us upto 65536 evolutions of schema. But to be on safer side, we could use 3 bytes for encoding version as that may be large enough while still saving on 1 byte. At scale and particularly for smaller events, saving 1 byte per event may yield considerable savings. 

```
|       1 byte        |     2-4 byte     | <serialized event's length>  |
|    Encoding format  |  Schema Version  |       Serialized Data        |
```

Consequently, as clients would deserialize the event using Pravega's Serializers, the serializer would first read the schema version and retrieve the schema from the Schema Registry and cache it. So readers will only call into Schema Registry everytime they encounter a new schema id.

Following is a representational code of PravegaSerializer:
```
    abstract class PravegaSerializer<T> implements Serializer<T> {
        SchemaData schema;
        SchemaRegistryClient client;
        Cache<byte[], VersionInfo> versionCache;
        Cache<VersionInfo, SchemaData> schemaCache;

        @Override
        public ByteBuffer serialize(T obj) throws ExecutionException {
            byte[] fingerprint = schema.getSchemaFingerprint();
            VersionInfo schemaVersion = versionCache.get(fingerprint, () -> client.getSchemaVersion(fingerprint));
            ByteBuffer byteBuffer;

            byteBuffer.put(PROTOCOL);
            byteBuffer.put(schemaVersion.toBytes());
            serialize(obj, schema, byteBuffer);
            return byteBuffer;
        }

        @Override
        public T deserialize(ByteBuffer data) throws ExecutionException {
            SchemaData writerSchema = null;

            byte[] bytes = new byte[Integer.BYTES];
            data.get(bytes, 1, Integer.BYTES);
            VersionInfo versionInfo = VersionInfo.fromBytes(bytes);
            writerSchema = schemaCache.get(versionInfo, () -> client.getSchema(versionInfo));
            
            return deserialize(data, writerSchema, schema);
        }

        abstract void serialize(T var, SchemaData schema, ByteBuffer buffer);
        abstract T deserialize(ByteBuffer var, SchemaData writerSchema, SchemaData readerSchema);
    }
```

PravegaSerializers will hide the interaction with schema registry and cache the schema locally as well. For primitive schema types, the serializer will not embed the version information. For complex types the version will be read and written using above logic. And then appropriate derived class's implementation for serializing/deserializing the data will be invoked. 
Pravega will provide implementation for popular serialization systems. For example, for Avro and Protobuf we will have implementation as PravegaAvroSerializer and PravegaProtobufSerializer respectively. Developers can also supply custom implementation of `Serializer`. 

Example for avro:
```
        PravegaAvroSerializer<MyEvent> serializer = new PravegaAvroSerializer<>(AvroSchema.of(MyEvent.class));
```
Example for protobuf:
```
        byte[] schemaAsByteArray = // get proto descriptor for MyEvent 
        SchemaData schemaData = new SchemaData(schemaAsByteArray);
        PravegaProtobufSerializer<MyEvent> serializer = new PravegaProtobufSerializer<>(schemaData);
```
Example for custom serializer:
```
        byte[] schemaAsByteArray = // get schema as byte array
        SchemaData schemaData = new SchemaData(schemaAsByteArray);
        MyEventSerializer<MyEvent> serializer = new PravegaSerializer<>{ 
             // custom implementation with serialization for MyEvent
        };
```

Writer and reader instantiation:
```
        EventStreamWriter<MyEvent> writer = clientFactory.createEventWriter(stream, serializer,
                EventWriterConfig.builder().build());
        EventStreamReader<MyEvent> reader = clientFactory.createReader("reader",
                readergroup,
                serializer,
                ReaderConfig.builder().build());
```

## Compatibility check during development phase
Preventing incompatible events to be ingested into Pravega at runtime has clear advantages as discussed above. However, it is imperative to prevent such mistakes during development phase. The objective is to allow developers to run schema validation against a stream in production while developing on next version of their application. They should ideally be able to run validation on their development environment, on their dev machines. There should be tools available to facilitate integrating schema validation in Continuous integration pipeline before every commit or as part of periodic builds.

There is merit in building tooling that integrate with registry running in production. The registry should expose apis to retrieve all schemas and also perform schema compatibility checks. We should be able to build simple tools and maven plugins that could allow developers to validate their schemas against the scemas in the registry. Schema apis are designed to expose and perform compatibility checks. However, development of such a tool is outside the scope of this PDP and shall be addressed separately. 

## Multiple Language Support:

With multiple language binding support coming to pravega clients, it will mean supporting PravegaSerializers wrappers in each of those languages. We use a simple encoding and leave the actual event serialization on underlying serializer for SchemaType. So as long as we have serializer either available in RUST or the higher layer language binding, we can support schema registry by building PravegaSerializer in the language of choice. 

## Rule engine for schema validation
Users may want to perform more semantic checks over and above compatibility checks at the time of registration of new schema. For this purpose we may provide a way for them to express these rules and run these validation rules for the schema against existing schemas for the stream. This can be a future direction which can provide benefit to users. 

## Discarded Alternatives
1. Building an avro only schema registry.
We did not want the schema management to be tied to a specific serialization format. We wanted to abstract the concepts of the registry and have applications using different serialization formats reap benefits of the registry. It may be the case that in first implementation we have more capabilities light up for avro as compared to other formats (for example, compatibility checks) but restricting ourselves to one format would be detrimental. 

2. Support for storing SerDe libraries and dynamically loading SerDe jars into runtime jvm. 
The idea stemmed from extending benefits of a centralized service to serialization systems that do not support an external schema defined with an IDL. The use case and benefits would be similar to sharing of schema - essentially allowing applications to know and interpret the structure of the data. This was rejected because the proposal to load SerDe dynamically at runtime would have serious security implications of loading arbitrary pieces of code into a runtime. 

There is still merit in making these SerDe available centrally to be used for dynamic linking at deployment time.Though that can also be achieved through other mechanisms like out of band sharing of SerDe and we do not need to build support for it in schema registry. 
 
3. Relegating schema validation to only a development time activity with tooling to integrate schema storage with code repository.
We discussed and evaluated whether schema management is primarily a development time activity or whether it could have benefits during runtime as well. The discussion ranged from considering development time tooling for schema management to facilitate greater decoupling and reduced coordination across teams working on downstream and upstream applications. 
We realized that there is definitely merit in providing development time tools, but that activity is completely decoupled from the purposes a schema management layer serves at runtime. And the registry service with schema evolution support can also be leveraged during development phase if we build tooling that allowed developers to automatically have their schema changes validated against the schema in the registry.  

4. Using third party schema registries for schema management. 
We explored many available third party schema registries built for streaming data. They were either tightly coupled with a specific serialization format or provided a view of the schemas in context of specific streaming system. Another problem with these registries was their schema storage backends which would require management of an additional durable storage system when pravega itself is a highly scalable durable and consistent storage backend. 

## Future improvements
1. Support for additional Data Storage/Serialization Format schemas.
2. Pluggable Compatibility Checkers for custom schema formats.
3. Integration with Psearch treat schema as a document and index and expose apis to search schema or fields.
4. Integration with security systems and governance systems like Atlas. 
5. Multiple language support for client sdk.
