## Motivation

Pravega's streams are designed to ingest and read streams of raw bytes. However, applications that use pravega streams typically work with typed events. These events have a structure, with fields and values. This information about the structure of the data may or may not be present with the serialized data that is written into pravega. Pravega does not impose any data format or structure. Pravega transmits raw bytes and leaves the responsibility of type safety on applications.

The application must be aware of event type being written into and read from a stream; and be responsible for serialization and deserialization of these events. This works without any complications if the structure or format of the data being written never changes. However, in real life in the long run, as business needs change, applications may need to evolve the structure overtime to add or remove information from these events. The writers may be updated to publish newer version of the data and it may break downstream readers if they were running with an older version of the data. So, the application needs to ensure that the downstream readers are able to read and process the data written by upstream writers.

Theoretically, each event in the stream could potentially be of a different schema. For downstream applications to be able to successfully process the event, they need to be aware of the schema. Which implies this information must be made available downstream. It is too much of an overhead if the schema is included along with the data as schema definition could be bulky and including it with every event would be detrimental. So, applications may have to build an out of band coordination mechanism for communicating the schema of each event written by upstream writers to downstream readers.

Currently, the burden of sharing the schema and ensuring compatibility lies solely on the application. And that means each application needs to implement their own schema management scheme independently.

If schema management can be performed at the Streaming Storage layer, then all applications relying on the streaming storage can benefit from a centralized single source of truth about the format of the data. Better still, if the central schema management can enforce schema evolution strategies and prevent events with incompatible schemas to be written by the upstream applications then it will simplify the application development for stream processing by a great deal.

So, the objective is to provide a way for applications to declare schemas and have a way to evolve this schema and communicate these changes to downstream applications so that they can react to and process events with different schemas.

## Schema Registry:

We propose to build a new service in Pravega called Schema Registry. A schema registry is a centralized single source of truth about schemas of data stored in a pravega stream. It will not just store the schemas but will also enforce compatibility checks as schemas are evolved.

Schema Registry will expose APIs that could be used to register initial schemas followed by their newer versions for any stream. The registry will either accept or reject new schema versions based on the preselected schema evolution and compatibility strategy.

Applications will register an initial schema with the _Schema Registry_ that describes their data in the stream. As their business needs change, they can evolve these schemas by registering newer versions of the schemas subject to compatibility checks.

As applications instantiate pravega clients with a specific schema, a call to schema registry would be made that would either implicitly register the client's schema or retrieve the version if the said schema was already registered.

A chief function of schema registry is to enable schema evolution while adhering to compatibility strategy chosen for a stream. This means validating new schemas against, potentially, all existing schemas for compatibility.

Pravega will continue to be decoupled from serialization format and only deal with raw bytes. Hence, schema registry is designed to be generic and extendible and be able to support multiple serialization systems. More importantly, it is optional, and users can continue to use pravega streams without using schemas.

Typically, the applications would prefer a serialization system that supports describing the structure of data in a formal language and allows them to evolve the schema. The popular choices are Avro, Protobuf, Thrift. The new schema registry will provide in house validation for these popular serialization formats, while it is designed to be plugged with custom schema validation code for any custom serialization system too.

Design Goals:

- Provide a centralized service for storing and retrieving schemas.
- Assign and store versioned history for schemas for a stream.
- Allow evolution of schema and accept or reject new schemas based on chosen compatibility settings by validating against existing versions.
- Support multiple schema types like Avro, Protobuf, thrift and even custom schema formats such that Schema Registry is fully pluggable.
- Allow each schema owners to choose compatibility strategy.
- Modify pravega clients to be instantiated with specific schemas.
- Provide Serializers that handle schema storage and retrieval from the registry. They also include schema version information along with the serialized data.

Non-goals:

- No enforcement of schema on the data path.

## **Design**

Schema Registry stores a versioned history of all schema versions on a per stream basis. It provides serializers that plug into Pravega clients that handle schema storage and retrieval for events written with schema information. A schema is registered against a Stream will be scoped under the namespace identified by fully qualified scoped stream name. Each evolution of a schema will be represented by a SchemaInfo object. A schemaInfo object encapsulates schema type along with schema representation in binary form.

Schema enforcement will only happen when a new client is instantiated with a new Schema. It will not interfere with the data path on segment store service. 
This means if the schema evolves to a newer incompatible version, any existing writer which was instantiated with an older schema may continue to write into the stream as it will no longer connect with schema registry. The responsibility of stopping or upgrading older writers and readers lies with the application and the order of upgrade for downstream and upstream will depend on the compatibility strategy.

So, as an example, as writers are instantiated with a schema, the schema would be sent to Schema Registry. The schema registry will verify if the schema is a new or an existing schema. For new schema, it will perform schema compatibility validation and will accept or reject the schema accordingly. For existing schema, if it's an older version which is incompatible with latest version of schema then it will be rejected. Similarly, readers will read using the schema they are instantiated with. During instantiation of a reader with a schema, it will send the schema to the registry which will validate the compatibility (and register new schema version if not already present).
## Architecture

Schema Registry can be a separate microservice or it can be hosted within Pravega Controller Service. That design choice is open for discussion. Irrespective of the choice, schema registry will be distributed and backed by durably storing its metadata in pravega tables. We can go with a single leader Registry instance or we could rely on distributed updates to schema metadata while relying on optimistic concurrency updates of schema.

The writers and readers will continue to write and read raw bytes into pravega segments. Schema registry will outside of data path and writers and readers can communicate with it whenever they encounter a change in the schema.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/architecture.png)

## APIs:

Following are the logical APIs exposed by the schema registry. It will be exposed over both GRPC and REST APIs.
```
    interface SchemaRegistry {
        void addStream(String scope, String stream, Compatibility compatibility, SchemaType type);

        VersionInfo updateSchema(String scope, String stream, SchemaInfo schema, VersionInfo previousVersion);

        SchemaInfo getSchema(String scope, String stream, VersionInfo version);

        SchemaInfo getLatestSchema(String scope, String stream);

        VersionInfo getSchemaVersion(String scope, String stream, byte[] fingerprint);

        boolean checkCompatibility(String scope, String stream, VersionInfo writeVersion, VersionInfo readVersion);

        List<SchemaWithVersion> getAllSchemas(String scope, String stream);

        class SchemaWithVersion {
            SchemaInfo schema;
            VersionInfo version;
        }

        class VersionInfo {
            int version;
        }

        class SchemaInfo {
            SchemaType schemaType;
            byte[] schemaData;
        }
    }
```
```
enum SchemaType {
    None,
    // region Primitive    
    Byte,
    Boolean,
    Int32,
    Int64,
    Float,
    String,
    Byte[],
    // endregion
    //region complex
    Avro,
    Protobuf,
    Thrift,
    Json,
    // endregion
    Custom
}
```

Schema Registry will support multiple types of serialization systems. For primitive SchemaTypes the payload SchemaData will be null. For Complex data types, like Avro, proto etc, the schema would be send in binary or String form. For custom schema type, the user needs to provide the schema in binary form. The custom schema format is not interpreted by Pravega systems or schema registry.

## Stream Configuration

Schema specific properties will be added to stream configuration. When one creates a new stream, they could enable or disable enforcing Schema validation. If schema validation is enforced, then only writers instantiated with a schema can be allowed to function.

If schema for a stream is enforced, then users have to select a Compatibility Strategy to be used for schema validation for the stream.
```
StreamConfiguration {
    …
    boolean isSchemaValidationEnforced;
    SchemaType type;
    CompatibilityStrategy strategy;
}
```

Schema related properties of Stream configuration can be updated, however, schemaType can only be updated if compatibility strategy is NONE. 

Stream admins can choose one of following values for CompatibilityStrategy:

- OUT\_OF\_BAND/EXTERNAL: Allow all schema changes without any compatibility check. The responsibility to manage compatibility is left to the schema owner out of band.
- BACKWARD and BACKWARD\_TRANSITIVE: Validate that new schema can be used to read data written using older schema.
- FORWARD and FORWARD\_TRANSITIVE: Validate that old schema can be used to read data written using newer schema.
- FULL and FULL\_TRANSITIVE: Validate that schemata are compatible in both forward and backward directions. Old schema can be used to read data from new schema and new schema can be used to read data from old schema.
- DISABLE: Disallow any schema evolution/modification.

\* TRANSITIVE property implies compatibility check against all previous schemas. Non transitive checks only against previous schemata.


## Compatibility Checks

Schema Registry will perform schema compatibility checks while accepting changes to schemas. A new schema will only be added to the registry Schema Registry will contain CompatibilityCheckers for each schema type.

Compatibility checks are per stream, so schemas versions are scoped within a stream. Which means an identical schema on a different stream will have a different version in that stream's namespace.

This above set of compatibility strategies is identical to Kafka and Pulsar's Schema Registries.

As Schema Registry receives the schema from a pravega client, it locates the Compatibility checker corresponding to the schema type and the registered compatibility level for the stream. It then applies the Compatibility checker on the new schema against existing schemas with selected strategy.
![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/compatibility.png)

To start with, we will only support Compatibility checker for Avro and Json. Going forward we will look to include compatibility checkers for popular schema formats like protobuf, thrift etc.

There are two reasons for starting with Avro. a) Avro is one of the most popular serialization formats. b) Avro has libraries to validate schemas for compatibility with support for multiple strategies namely &quot;CanRead&quot;, &quot;CanBeRead&quot; and &quot;MutualRead&quot;. These can be mapped to backward, forward and full strategies as listed above.

## Pravega Clients – Writers and Readers

From application's perspective, there is no change in APIs used for writers and readers for instantiation, writes and reads. Respective create methods on ClientFactory for writers and readers will continue to be used to create pravega clients. However, a new abstract implementation of Serializer interface called PravegaSerializer will be provided which should be used if applications want to make use of Schema Registry. This implementation hides away the complexity of communicating with schema registry. Its implementations will support popular serialization systems and also custom serializers that application may want to use.

During writer/reader instantiation, PravegaSerializers will automatically contact schema registry with the supplied schema and schema registry with either register the initial schema or evolve the schema if it does not exist.

If the supplied schema already exists in the registry, then the schema registry performs compatibility validation with the latest schema before accepting or rejecting the schema.

Events written using a writer with schema will include schema version with serialized data. This will enable downstream readers to retrieve the schema and use it for deserialization.

![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/schema%20registry.png)

## PravegaSerializers:

The PravegaSerializer will be instantiated with Schema and schema registry Uri. The Schema supplied can be one of Primitive schema type, a known Complex schema type or a Custom schema type. This schema will be converted into bytes and sent to SchemaRegistry as a payload inside SchemaInfo. 
If they are instantiated with PravegaSerializers then they will automatically communicate with Schema Registry, otherwise it will continue as it does today.
 
During writer's creation, the clientFactory's createEventWriter method will also check with controller if schema is enforced and if enforced, then it will reject writers that do not supply an implementation of PravegaSerializers.
Pravega serializer would embed this version number with every message. It will also maintain a cache of retrieved schemas with version ids. So writers will need to contact schema registry only once.

We will use following structure for encoding schema id with each serialized event. It will take up 5 additional bytes per event.

```
|       1 byte        |     4 byte     | <serialized event's length>  |
|    Encoding format  | Schema Version |       Serialized Data        |
```

Consequently, as clients would deserialize the event using Pravega's Serializers, the serializer would first read the schema version and retrieve the schema from the Schema Registry and cache it. So readers will only call into Schema Registry everytime they encounter a new schema id.

Following is a representational code of PravegaSerializer:
```
    abstract class PravegaSerializer<T> implements Serializer<T> {
        SchemaData schema;
        SchemaRegistryClient client;
        boolean enforceCompatibilityForReaders;
        Cache<byte[], VersionInfo> versionCache;
        Cache<VersionInfo, SchemaData> schemaCache;

        @Override
        public ByteBuffer serialize(T obj) throws ExecutionException {
            byte[] fingerprint = schema.getSchemaFingerprint();
            VersionInfo schemaVersion = versionCache.get(fingerprint, () -> client.getSchemaVersion(fingerprint));
            ByteBuffer byteBuffer;
            if (isPrimitive()) {
                byteBuffer.put(PROTOCOL);
                byteBuffer.put(schemaVersion.toBytes());
            }
            serialize(obj, schema, byteBuffer);
            return byteBuffer;
        }

        @Override
        public T deserialize(ByteBuffer data) throws ExecutionException {
            SchemaData writerSchema = null;
            if (isPrimitive()) {
                byte[] bytes = new byte[Integer.BYTES];
                data.get(bytes, 1, Integer.BYTES);
                VersionInfo versionInfo = VersionInfo.fromBytes(bytes);
                writerSchema = schemaCache.get(versionInfo, () -> client.getSchema(versionInfo));
            }
            return deserialize(data, writerSchema, schema);
        }

        abstract void serialize(T var, SchemaData schema, ByteBuffer buffer);
        abstract T deserialize(ByteBuffer var, SchemaData writerSchema, SchemaData readerSchema);
        abstract boolean isPrimitive();
    }
```

PravegaSerializers will hide the interaction with schema registry and cache the schema locally as well. For primitive schema types, the serializer will not embed the version information. For complex types the version will be read and written using above logic. And then appropriate derived class's implementation for serializing/deserializing the data will be invoked. 
Pravega will provide implementation for popular serialization systems. For example, for Avro and Protobuf we will have implementation as PravegaAvroSerializer and PravegaProtobufSerializer respectively. Developers can also supply custom implementation of `Serializer`. 

Example for Integer:
```
        PravegaPrimitiveSerializer<Integer> serializer = new PravegaPrimitiveSerializer<>();
```

Example for avro:
```
        PravegaAvroSerializer<MyEvent> serializer = new PravegaAvroSerializer<>(AvroSchema.of(MyEvent.class));
```
Example for protobuf:
```
        byte[] schemaAsByteArray = // get .proto schema for MyEvent 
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
## Historical Processing:

There is nothing special that we do for historical processing. We can have data corresponding to multiple versions of schema in a stream. If schema compatibility is non transitive, then the schema of reader may be incompatible with different schema versions that it encounters. Schema registry exposes methods to retrieve specific schemas and also a method to retrieve entire history of a stream's schema. For example, with Avro, with the writer's schema from Schema Registry, the events could be deserialized into generic objects and applications can choose their business logic for how to process them.

## Multiple Language Support:

With multiple language binding support coming to pravega clients, it will mean supporting PravegaSerializers wrappers in each of those languages. We use a simple encoding and leave the actual event serialization on underlying serializer for SchemaType. So as long as we have serializer either available in RUST or the higher layer language binding, we can support schema registry by building PravegaSerializer in the language of choice. 