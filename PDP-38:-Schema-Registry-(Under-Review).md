## Motivation

Pravega streams store sequences of bytes and pravega does not validate the information in these events. However, applications typically require encoding this information in a structured format. And as the business needs change, this structure may also need to change/evolve to handle new requirements. 

To handle this, applications would want to use serialization systems that support schemas allow for evolution of schemas. With schemas, they can define the structure of the data in an event while ensuring that both upstream and downstream applications use the correct structure. And over time, evolve this schema to incorporate new business requirements. Without a schema evolution support, if the upstream writers were updated to publish newer structures of data, it may break downstream readers if they were running with an older version of the data. 

Different serialization systems have different requirements from the schema at the time of serialization and deserialization. For some serialization systems, like avro, it is required for applications to know the write time schema during deserialization. Even self-describing serialization formats like json benefit from sharing the schema that describe the type of fields unambiguously. For others, like protobuf and thrift, even though a write time schema is not essential for deserialization, the applications benefit from a controlled evolution of schemas that guarantee compatibility. Allowing applications to have a way of knowing the schema with which the data was written and evolving schemas while satisfying compatibility requirements can greatly simplify working with and building streaming data pipelines. 

When schemas are allowed to change in compatible fashion then downstream applications continue to consume data without worrying about breaking because of unexpected changes to structures.  However, including the schema with each event induces an overhead, especially when the schema is larger than the serialized data. Also, in the absence of schema management support from streaming storage layer, applications have to build an out of band coordination mechanism for potentially exchanging and evolving schemas for the data in the stream.

Given that schema management is a common requirement of applications, it is desirable to perform it at the Streaming Storage layer. With such a mechanism, all applications relying on the streaming storage can benefit from a single source for keeping and fetching the format of the data. A central schema management can additionally enforce schema evolution strategies and prevent events with incompatible schemas to be written by the upstream applications, consequently simplifying the application development for stream processing.

The goal of this work is to provide a way for applications to declare schemas and have a way to evolve this schema and communicate these changes to downstream applications so that they can react to and process events with different schemas.

## Schema Management and Application Use Cases:
Let us take time to formally define a few concepts that will be meaningful while talking about schema management. 

Schema Evolution: Schema evolution is simply changing the schema used in a stream. Serialization systems that support schema evolution allow using different schemas during writes and reads. In such cases a valid evolution requires that schemas be compatible as they are changed. 

Compatibility: Two schemas are said to be compatible if data written using one schema can be read using another schema. Two  schemas can be compatible in either backward, forward or both directions. The rules of compatibility will typically be different for different serialization systems. 

It is important to note that Schema evolution and compatibility are generic concepts and not specific or limited to a particular serialization system. However, different serialization systems will have different notions what compatibility means for them and how schemas can be evolved with respect to their notion of compatibility. So, think of compatibility and evolution as generic concepts that are applicable to all serialization systems that require a schema and allow for their evolution. It is important to call out that we are talking about a schema management layer that does not tie itself to any single schema format. Any subsequent discussion about these concepts should be taken with that view. 

For schema management we propose to build a centralized registry which is single source of truth about schemas of data stored in a pravega stream. It will not just store the schemas but will also enforce compatibility checks as schemas are evolved. 

The schemas will be grouped in the context of a pravega stream and stored as a versioned history that describes how schemas were evolved. Let us call this layer Schema Registry Service. The registry service will provide an interface, a REST endpoint, for storing and retrieving schemas.

The presence of a schema registry service that enforces compatibility enables a greater decoupling and reduced coordination during the development phase between different teams working against the data in a stream. Teams can work independently, with the assurance that their changes will not break any other application running of the stream. 

To use the registry, an application would submit schemas to the service, where they will be subjected to compatibility checks and the service would either accept or reject schemas from being included for the stream. The accepted schemas will become part of a versioned history and will be assigned unique reference identifiers. 

The registry service will be complimented by a registry client which will be used in the data path during writes and reads. During write phase, the registry client will include writer schema identifiers along with the payload. During read phase, the registry client will resolve identifiers to schemas by retrieving them from the registry service. Including schema identifiers instead of actual schemas has advantages of reduced payload size while accruing benefits of sharing schema with downstream applications. 

As mentioned earlier, the benefits sharing schema with downstream applications is not limited to formats like avro where reader requires the writer schema for deserialization. 

Generally, applications are authored to include a specific schema in the code which it uses to employ a schema on read strategy to interpret the information in the events. However, there are a class of applications that are authored without any specific schema and can work by knowing the schema at the time of data processing. 

To broadly understand the use case, we will classify applications into two broad categories. 
1. Applications with implicit knowledge of structure of data they work with by having the schema embedded in the code. These are your typical applications that are compiled with specific schemas (or corresponding generated classes) and their business logic is tightly coupled with a specific structure in which they want to process the data. 
2. Applications that do include specific schemas at compile time. They dynamically react to data they need to process. Examples of such applications would include some SQL query application over streaming data. The application may not be hard coded with a schema but will request the registry service for a compatible schema that it can use to write and read data into the stream using SQL commands. 

The first class of applications can benefit from sharing of schema for formats like avro or json for deserialization. Choosing a serialization format that supports schema evolution and a schema registry that performs compatibility checks before accepting any new writers will prevent upstream applications from introducing incompatible events into the stream that could break downstream applications. They can also benefit from the enforced evolution of schemas in compatible manner, allowing downstream and upstream applications to be highly decoupled. This allows for lesser coordination between different teams and this faster development cycles and higher productivity. 

The second class of applications benefit greatly from the presence of a central store for schemas that describe the data within a stream. These applications can process data in a stream by applying the structure described in the schema on the data that they read at the runtime by dynamically assessing the schema corresponding to the event. This structured data can then be used to perform any meaningful business processing of the data. 

For example, there could be applications that could start by retrieving a schema from the registry and employ schema on read to view all of the data with a common structure. 

There could be other types of applications that make use of the write time schema to apply structure on each event individually and process each event independently.  

A schema registry service enables all such applications by making write time schemas available with downstream applications and with enforcement of compatibility during schema evolution guarantees that these applications will not break even as schemas are evolved. 

Let us take a concrete example application – imagine an SQL application that provides tabular views of data in pravega streams which is configured with pravega cluster and registry. They would want the view data in the stream in a tabular form, thus assume a fixed structure for all events as they are deserialized. 

Users could simply express their SQL queries as follows.
```
CREATE STREAM sensorData WITH (PRAVEGA-STREAM='scope/sensorDataStream'); 
SELECT * FROM sensorData;
```

The application would contact the registry service to retrieve a registered (typically latest) schema and using its structure, it would apply schema on read on all events in the stream to give tabular views could of the streaming data.
Take another example, this time imagine an indexing application that wants to index each event in the stream individually. While indexing event, this search application would retrieve the write time schema from the registry and apply that structure on the event and create a document with all the fields in the event and index it with a search engine.  

Such applications are made possible by managing schemas at a central location, the aforesaid schema registry service. Without a central service, the schemas would have to be shared out of band or in ad hoc manner and each application developer would invent their own mechanisms. 

## Schema Registry Service:
Schema registry is a central store for schemas within a stream. It would store a versioned history of schemas for a stream and provide REST interface for accessing them.

Pravega will continue to be decoupled from serialization format and only deal with raw bytes. The management of schema via schema registry is optional and applications can continue to use pravega streams without using schema management provided by a central service.

Applications will describe a stream with a chosen compatibility setting for the stream and register it with the _Schema_Registry_. Compatibility setting is a policy that tells the registry service which kind of changes to the schema are allowed and which are disallowed. 

Typically, they will register an initial schema with the registry that describes their data in the stream. As their needs change, they will evolve these schemas in the registry by submitting new schemas that will then be subjected to compatibility checks before either being accepted or rejected by the service.

The schema registry will maintain a versioned history of schemas, which means, as schemas are evolved, registry would maintain a strict order in which schemas were changed. Each schema in this ordered history would be identified by a version identifier assigned by the registry. Subsequently, in this document, this will be referred to as schema version. 

Applications will instantiate pravega clients with schema registry client that will take care of all communication with the registry service. When an application chooses a schema to work with, a call to the registry service would be made that would either implicitly register the client's schema or retrieve the version if the said schema was already registered.

A chief function of schema registry is to enable schema evolution while adhering to compatibility strategy chosen for a stream. The registry service will offer multiple types of compatibility like backward (transitive), forward (transitive), bi-directional (transitive), disabled, and allow-all. Based on the chosen compatibility setting, new schemas will be checked against potentially all existing schemas for compatibility.

It is important to call out that these compatibility settings are not serialization format specific. The notion of what is compatible may differ for different serialization systems, but compatibility as an abstract concept and these compatibility settings are valid for all serialization systems that allow schema evolution. Hence, schema registry will be designed to be generic and extendible and be able to support multiple serialization systems. 

Typically, the applications would prefer a serialization system that supports describing the structure of data in a formal language and allows them to evolve the schema. The popular choices are Avro, Protobuf, Thrift. The new schema registry will aim to provide compatibility validation for popular serialization formats, while at the same time, it will be designed to be plugged with custom schema validation code for any custom serialization system too.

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

Schema Registry will support multiple types of serialization systems. For data types like Avro, proto etc, the schema would be sent in binary or base64 encoded String. For custom schema type, the user needs to provide the schema in binary form. The custom schema format is not interpreted by Pravega systems or schema registry.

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

Compatibility checks are per stream, as schemas versions are scoped within a stream. Which means an identical schema on a different stream will have a different version in that stream's namespace.

As Schema Registry receives the schema from a pravega client, it locates the Compatibility checker corresponding to the schema type and the registered compatibility level for the stream. It then applies the Compatibility checker on the new schema against existing schemas with selected strategy.

Pravega will allowing following generalized schema compatibility checks:
![](https://github.com/shiveshr/pravega-1/blob/image/documentation/src/docs/img/compatibility.png)
How optional fields or optional values are described in different serialization systems can vary but at a conceptual level, this matrix describes rules for compatibility. 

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