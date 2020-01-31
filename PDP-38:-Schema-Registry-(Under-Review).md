## Motivation

Pravega's streams are designed to ingest and read streams of raw bytes. However, applications that use pravega streams typically work with typed events. These events have a structure, with fields and values. This information about the structure of the data may or may not be present with the serialized data that is written into pravega. Pravega does not impose any data format or structure. Pravega transmits raw bytes and leaves the responsibility of type safety on applications.

The application must be aware of event type being written into and read from a stream; and be responsible for serialization and deserialization of these events. This works without any complications if the structure or format of the data being written never changes. However, in real life in the long run, as business needs change, applications may need to evolve the structure overtime to add or remove information from these events. The writers may be updated to publish newer version of the data and it may break downstream readers if they were running with an older version of the data. So, the application needs to ensure that the downstream readers are able to read and process the data written by upstream writers.

Theoretically, each event in the stream could potentially be of a different schema. For downstream applications to be able to successfully process the event, they need to be aware of the schema. Which implies this information must be made available downstream. It is too much of an overhead if the schema is included along with the data as schema definition could be bulky and including it with every event would be detrimental. So, applications may have to build an out of band coordination mechanism for communicating the schema of each event written by upstream writers to downstream readers.

Currently, the burden of sharing the schema and ensuring compatibility lies solely on the application. And that means each application needs to implement their own schema management scheme independently.

If schema management can be performed at the Streaming Storage layer, then all applications relying on the streaming storage can benefit from a centralized single source of truth about the format of the data. Better still, if the central schema management can enforce schema evolution strategies and prevent events with incompatible schemas to be written by the upstream applications then it will simplify the application development for stream processing by a great deal.

So, the objective is to provide a way for applications to declare schemas and have a way to evolve this schema and communicate these changes to downstream applications so that they can react to and process events with different schemas.

## A central schema store service
There are many classes of applications that would benefit from the knowledge of schema that was used to serialize the data. 
Including the schema with the data is particularly useful for streams where schema is evolved and there could be events with different schemas present. Some serialization format (e.g. avro) even mandate knowledge of writer schema during deserialization. Including schema with each event could have huge overheads, esp when the schema is larger than the serialized data. 
To cater to these needs, it would be nice if there was a central service that allowed efficient and durable storage and retrieval of schemas. 
This service would be complemented by a client side library that stores and retrieves schemas and caches them locally. 
This service would be a central registry of schemas that are grouped by streams. It would enforce compatibility checks as the schema within a stream is evolved. 

Presence of such a service would enable greater decoupling and reduced coordination during development phase between different teams working against the data in a stream. Teams can work independently, with the assurance that their changes will not break any other application running of the stream. 

By uploading schema into a registry and referencing them using a small identifier, has advantages of reduced payload size while accruing benefits of sharing schema with downstream applications.  

The benefits of registry are not limited only to formats like avro where writer schema needs to be presented to readers for deserialization. The knowledge of structure of data is advantageous even for self describing formats like json as without a schema the semantic meaning of fields may be lost. 
Furthermore, registry service would become enabler for certain class of applications that would benefit greatly from an ability to dynamically retrieve schemas for the data from a stream and can process data in streams without any prerequisite knowledge of schema. 

To broadly understand the use case, we will focus on types of applications and classify them into two broad categories. 
1. Applications with implicit knowledge of structure of data they work with by having the schema embedded in the code. 
2. Applications that do not have schema included in their code base and dynamically react to data they need to process.  

First class of applications would have writer applications produce events with writer schema into pravega streams. And reader applications would use their reader schema to deserialize and read events back from the stream in a structure by doing schema on read. They dont necessarily have a need to share writer schema with reader applications (except if the serialization format mandates it, a la avro). 
However, even these classes of applications can benefit from presence of schema registry if schemas in the stream are evolved in accordance to compatibility requirements. Choosing a serialization format that supports schema evolution and a schema registry that performs compatibility checks before accepting any new writers will prevent upstream applications from introducing incompatible events into the stream that could break downstream applications. 
This allows for lesser coordination between different teams and this faster development cycles and higher productivity. 

Second class of applications typically require writers to share schemas such that downstream applications can use them. 
Even in this classification, we can categorize these applications into two sub categories - 
1. Applications that need to know the schema metadata for each event individually. 
Example of such an applications would be psearch. They may need an ability to deserialize the event, by using the writer schema, into a generic record. 
2. Applications that apply a schema on read on all records. But they may retrieve this schema dynamically corresponding to the data source they need to work against. As long as that schema is compatible with the write time schema they can safely apply schema on read to read the data.
Example of such an application would be SQL. They would want the view data in the stream in a tabular form, thus assume a fixed structure for all events as they are deserialized. 

These applications require a mechanism to retrieve schema for the data in the stream, either for each event or a single compatible schema to process all events. A central registry that exposes service apis to retrieve schemas corresponding to a stream and also allows for evolution of schemas within the stream with guarantees that downstream applications will not break. 
Take following use case as an example: 
Imagine an SQL application that provides tabular views of data in pravega streams which is configured with pravega cluster and registry. 
Users could simply express their SQL queries and the schema would be retrieved automatically from the registry and usingits structure, tabular views could be created on streaming data.
```
CREATE STREAM sensorData WITH (PRAVEGA-STREAM='scope/sensorDataStream'); 
SELECT * FROM sensorData;
```

Take another example, this time psearch for searching on streams. While indexing event, as psearch reads from a stream, it can automatically retrieve schema for the data and use the deserializer to read event and create a document with all the fields in the event to index.  

## Schema Registry:

We propose to build a new service in Pravega called Schema Registry. A schema registry is a centralized single source of truth about schemas of data stored in a pravega stream. It will not just store the schemas but will also enforce compatibility checks as schemas are evolved.

Schema Registry will expose APIs that could be used to register initial schemas followed by their newer versions for any stream. The registry will either accept or reject new schema versions based on the preselected schema evolution and compatibility strategy.

Applications will register an initial schema with the _Schema Registry_ that describes their data in the stream. As their business needs change, they can evolve these schemas by registering newer versions of the schemas subject to compatibility checks.

As applications instantiate pravega clients with a specific schema, a call to schema registry would be made that would either implicitly register the client's schema or retrieve the version if the said schema was already registered.

A chief function of schema registry is to enable schema evolution while adhering to compatibility strategy chosen for a stream. This means validating new schemas against, potentially, all existing schemas for compatibility.

Pravega will continue to be decoupled from serialization format and only deal with raw bytes. Hence, schema registry is designed to be generic and extendible and be able to support multiple serialization systems. More importantly, it is optional, and users can continue to use pravega streams without using schemas.

Typically, the applications would prefer a serialization system that supports describing the structure of data in a formal language and allows them to evolve the schema. The popular choices are Avro, Protobuf, Thrift. The new schema registry will provide in house validation for these popular serialization formats, while it is designed to be plugged with custom schema validation code for any custom serialization system too.

#### Design Goals:

- Provide a centralized service for storing and retrieving schemas.
- Assign and store versioned history for schemas for a stream.
- Allow evolution of schema and accept or reject new schemas based on chosen compatibility settings by validating against existing versions.
- Support multiple schema types like Avro, Protobuf, thrift and even custom schema formats such that Schema Registry is fully pluggable.
- Allow each schema owners to choose compatibility strategy.
- Modify pravega clients to be instantiated with specific schemas.
- Provide Serializers that handle schema storage and retrieval from the registry. They also include schema version information along with the serialized data.

Non-goals:

- No enforcement of schema on the data path after client initialization.

## **Design**

Schema Registry stores a versioned history of all schema versions on a per stream basis. It provides serializers that plug into Pravega clients that handle schema storage and retrieval for events written with schema information. A schema is registered against a Stream will be scoped under the namespace identified by fully qualified scoped stream name. Each evolution of a schema will be represented by a SchemaInfo object. A schemaInfo object encapsulates schema type along with schema representation in binary form.

Schema enforcement will only happen when a new client is instantiated with a new Schema. It will not interfere with the data path on segment store service. 
This means if the schema evolves to a newer incompatible version, any existing writer which was instantiated with an older schema may continue to write into the stream as it will no longer connect with schema registry. The responsibility of stopping or upgrading older writers and readers lies with the application and the order of upgrade for downstream and upstream will depend on the compatibility strategy.

So, as an example, as writers are instantiated with a schema, the schema would be sent to Schema Registry. The schema registry will verify if the schema is a new or an existing schema. For new schema, it will perform schema compatibility validation and will accept or reject the schema accordingly. For existing schema, if it's an older version which is incompatible with latest version of schema then it will be rejected. Similarly, readers will read using the schema they are instantiated with. During instantiation of a reader with a schema, it will send the schema to the registry which will validate the compatibility (and register new schema version if not already present).

## Architecture

Schema registry will be a new service with Rest Endpoint. Schema registry will be distributed and backed by durably storing its metadata in pravega tables and pravega streams. We can go with a single leader Registry instance or we could rely on distributed updates to schema metadata while relying on optimistic concurrency updates of schema.
The leader election could be facilitated by zookeeper, which is already present in pravega cluster. 

The writers and readers will continue to write and read raw bytes into pravega segments. Schema registry will outside of data path and writers and readers can communicate with it during initialization and/or whenever they encounter a new schema that they have not seen before.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/architecture.png)

## APIs:
We can expose these over both GRPC and REST APIs. Grpc is optional though and we can only work with a REST endpoint. 
Following are the logical APIs exposed by the schema registry. They are representational and not necessarily actual.

```
    interface SchemaRegistry {
        void addStream(String scope, String stream, @Nullable String eventType, Compatibility compatibility, SchemaType type);

        void updateStreamCompatibility(String scope, String stream, @Nullable String eventType, Compatibility compatibility);

        VersionInfo updateSchema(String scope, String stream,  @Nullable String eventType, SchemaInfo schema, VersionInfo previousVersion);

        SchemaInfo getSchema(String scope, String stream, VersionInfo version);

        SchemaInfo getLatestSchema(String scope, String stream, @Nullable String eventType);

        VersionInfo getSchemaVersion(String scope, String stream, @Nullable String eventType, SchemaInfo schema, byte[] fingerprint);

        boolean checkCompatibility(String scope, String stream, @Nullable String eventType, VersionInfo writeVersion, VersionInfo readVersion);

        boolean checkCompatibility(String scope, String stream, @Nullable String eventType, SchemaInfo schema);

        List<SchemaWithVersion> getAllSchemas(String scope, String stream, @Nullable String eventType);

        class SchemaWithVersion {
            SchemaInfo schema;
            VersionInfo version;
        }

        class VersionInfo {
            int version;
        }

        class SchemaInfo {
            SchemaType schemaType;
            String customSchemaTypeName; // used for custom schematype
            byte[] schemaData;
            Map<String, String> properties; 
        }
    }
```
```
enum SchemaType {
    None,
    Avro,
    Protobuf,
    Thrift,
    Json,
    Custom
}
```

Schema Registry will support multiple types of serialization systems. For data types like Avro, proto etc, the schema would be send in binary or String form. For custom schema type, the user needs to provide the schema in binary form. The custom schema format is not interpreted by Pravega systems or schema registry.

#### SchemaInfo
SchemaInfo will have a schema type and schema data in binary form. It will also include a key/value properties map which will hold user defined keys and values and can be used for tagging the schema. 

#### VersionInfo
Version is a 32 bit counter. The version is used to uniquely identify a schema within a stream. So all schemas within a stream will be uniquely identified by a unique version. 

#### Sub-grouping on EventType within a Stream:
To support scenarios like event sourcing, allowing multiple classes of events to coexist within a stream and are evolved independently, we propose a concept of sub grouping a stream into multiple `eventType` groups. Each sub-group will be the smallest unit where schemas are grouped, versioned and checked for compatibility. 
For streams that do not have any event class specified, a default stream level grouping will be used. 

So schemas are either evolved at stream level or at sub group, event Type, level. All Apis include an optional eventType parameters which identifies this subgroup within a stream.
Serializers and deserializers continue to write events with corresponding schema version. The event type information will always be included as an attribute in the schema properties. 

The notion of sub-grouping has implication for apps that want to use one specific schema for schema on read. They cannot deserialize all events with such a schema. In such cases, we can have a model for sub grouping as a qualifier to only process events of specific type while ignoring/skipping over events of other types. 
For example SQL apps can be authored to explicitly query for stream.subGroup instead of stream.

```CREATE STREAM sensorData WITH (PRAVEGA-STREAM='scope/sensorDataStream/heatSensors');```
The deserializer in this case could "skip" events that are not for the subgroup heatsensors and only deserialize and give a view over heatsensor data.

#### Compatibility:
Stream admins can choose one of following values for CompatibilityStrategy:

- OUT\_OF\_BAND/EXTERNAL: Allow all schema changes without any compatibility check. The responsibility to manage compatibility is left to the schema owner out of band.
- BACKWARD and BACKWARD\_TRANSITIVE: Validate that new schema can be used to read data written using older schema.
- FORWARD and FORWARD\_TRANSITIVE: Validate that old schema can be used to read data written using newer schema.
- FULL and FULL\_TRANSITIVE: Validate that schemata are compatible in both forward and backward directions. Old schema can be used to read data from new schema and new schema can be used to read data from old schema.
- DISABLE: Disallow any schema evolution/modification.

\* TRANSITIVE property implies compatibility check against all previous schemas. Non transitive checks only against previous schemata.

The compatibility settings will be applied at an event 

## Schema Storage

Since Pravega is a highly scalable reliable and durable storage system. Schema Registry will be backed by the pravega as the underlying storage layer. However, we will keep the storage backend is pluggable which allows administrators to choose a different storage backend which could be another registry or store. 

For each stream, all schema versions and compatibility settings will be stored in a dedicated pravega revisioned stream segment as it supports conditional writes. However, this has a drawback of putting limits of 8 Mb on the size of each writes. In the event that schemas can be much larger than 8 Mb, they can be stored using byte stream apis into a new stream. We dont suppose a lot of schemas to be larger than 8 Mbs, so we wont proliferate the number of such streams being created.  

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

Schema Registry will perform schema compatibility checks while accepting changes to schemas. A new schema will only be added to the registry if it satisfies compatibility checks.  Schema Registry will contain CompatibilityCheckers for each schema type.

Compatibility checks are per stream, as schemas versions are scoped within a stream. Which means an identical schema on a different stream will have a different version in that stream's namespace.

This above set of compatibility strategies is identical to Kafka and Pulsar's Schema Registries.

As Schema Registry receives the schema from a pravega client, it locates the Compatibility checker corresponding to the schema type and the registered compatibility level for the stream. It then applies the Compatibility checker on the new schema against existing schemas with selected strategy.
![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/compatibility.png)

To start with, we will only support Compatibility checker for Avro and Json. Going forward we will look to include compatibility checkers for popular schema formats like protobuf, thrift etc. We will also allow for pluggable compability checkers for custom schema formats.

There are two reasons for starting with Avro. a) Avro is one of the most popular serialization formats. b) Avro has libraries to validate schemas for compatibility with support for multiple strategies namely &quot;CanRead&quot;, &quot;CanBeRead&quot; and &quot;MutualRead&quot;. These can be mapped to backward, forward and full strategies as listed above.

## Pravega Clients – Writers and Readers

From application's perspective, there is no change in APIs used for writers and readers for instantiation, writes and reads. Respective create methods on ClientFactory for writers and readers will continue to be used to create pravega clients. However, a new abstract implementation of Serializer interface called PravegaSerializer will be provided which should be used if applications want to make use of Schema Registry. This implementation hides away the complexity of communicating with schema registry. Its implementations will support popular serialization systems and also custom serializers that application may want to use.

During writer/reader instantiation, PravegaSerializers will automatically contact schema registry with the supplied schema and schema registry with either register the initial schema or evolve the schema if it does not exist.

If the supplied schema already exists in the registry, then the schema registry performs compatibility validation with the latest schema before accepting or rejecting the schema.

Events written using a writer with schema will include schema version with serialized data. This will enable downstream readers to retrieve the schema and use it for deserialization.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/interaction.png)

## PravegaSerializers:

The PravegaSerializer will be instantiated with Schema and schema registry Uri. The Schema supplied can be one of Primitive schema type, a known Complex schema type or a Custom schema type. This schema will be converted into bytes and sent to SchemaRegistry as a payload inside SchemaInfo. 
If they are instantiated with PravegaSerializers then they will automatically communicate with Schema Registry, otherwise it will continue as it does today.
 
During writer's creation, the clientFactory's createEventWriter method will also check with controller if schema is enforced and if enforced, then it will reject writers that do not supply an implementation of PravegaSerializers.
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
        byte[] schemaAsByteArray = // get .proto schema for MyEvent or get avro schema from protobuf generated POJO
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
Preventing incompatible events to be ingested into Pravega at runtime has clear advantages as discussed above. However, it is imperetive to prevent such mistakes during development phase. The objective is to allow developers to run schema validation against a stream in production while developing on next version of their application. They should ideally be able to run validation on their development environment, on their dev machines. There should be tools available to facilitate integrating schema validation in Continuous integration pipeline before every commit or as part of periodic builds.

There is merit in building tooling that integrate with registry running in production. The registry should expose apis to retrieve all schemas and also perform schema compatibility checks. We should be able to build simple tools and maven plugins that could allow developers to validate their schemas against the scemas in the registry. Schema apis are designed to expose and perform compatibility checks. However, development of such a tool is outside the scope of this PDP and shall be addressed separately. 

## Multiple Language Support:

With multiple language binding support coming to pravega clients, it will mean supporting PravegaSerializers wrappers in each of those languages. We use a simple encoding and leave the actual event serialization on underlying serializer for SchemaType. So as long as we have serializer either available in RUST or the higher layer language binding, we can support schema registry by building PravegaSerializer in the language of choice. 

## Discarded Alternatives
1. Building an avro only schema registry.
2. Support for storing SerDe libraries and dynamically loading SerDe jars into runtime jvm. 
3. Relegating schema validation to only a development time activity with tooling to integrate schema storage with code repository.
4. Using third party schema registries for schema management. 

## Future improvements
1. Support for additional Data Storage/Serialization Format schemas.
2. Pluggable Compatibility Checkers for custom schema formats.
3. Integration with Psearch treat schema as a document and index and expose apis to search schema or fields.
4. Integration with security systems and governance systems like Atlas. 
5. Multiple language support for client sdk.