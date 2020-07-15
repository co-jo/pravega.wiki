### Discussions to Refer to 
* [Issue 3277](https://github.com/pravega/pravega/issues/3277)
* [Issue 3410](https://github.com/pravega/pravega/issues/3410)
* [Issue 3872](https://github.com/pravega/pravega/issues/3872)
* [Issue 3869](https://github.com/pravega/pravega/issues/3869)

### Permissions Required for Controller Operations

The following table lists the level of permissions required for the specified Controller gRPC/REST operation. All the data listed in the table below is verified to be correct as of 15-July-2020. 

|S.No.| Action | Resource String for Auth | Required Permission | gRPC method (in ``ControllerServiceImpl``) | REST controller method (in ``StreamMetadataResourceImpl``| 
|:--:|:-----------|:---------------:|:---------------:|:---------------:|:----------------------|
|1.| List scopes |  ``/``, and <br/>``<scope-name>`` for each scope|READ |-|``listScopes``| 
|2.| Get a scope |  ``<scope-name>`` |READ |-|``getScope``| 
|3.| Create a scope | ``/`` |READ_UPDATE |``createScope``|``createScope``| 
|4.| Delete a scope | ``/`` |READ_UPDATE |``deleteScope``|``deleteScope``| 
|5.| List streams | ``<scope-name>`` and <br/> ``<scope-name>/<stream-name>`` for each stream|READ |``listStreamsInScope``|``listStreams``| 
|6.| Get a stream | ``<scope-name>/<stream-name>`` |READ |-|``getStream`` |
|7.| Create a stream |  ``<scope-name>`` |READ_UPDATE |``createStream``|``createStream``| 
|8.| Update a stream |  ``<scope-name>/<stream-name>`` |READ_UPDATE |``updateStream``|``updateStream``| 
|9.| Update a stream's state |  ``<scope-name>/<stream-name>`` |READ_UPDATE |-|``updateStreamState``| 
|10.| Delete a stream |  ``<scope-name>/<stream-name>`` |READ_UPDATE |``deleteStream``|``deleteStream``| 
|11.| Truncate a stream |  ``<scope-name>/<stream-name>`` |READ_UPDATE |``truncateStream``|-| 
|12.| Seal a stream |  ``<scope-name>/<stream-name>`` |READ_UPDATE |``sealStream``|-| 
|13.| List reader groups | ``<scope-name>`` |READ |-|``listReaderGroups``| 
|14.| Get a reader group |  ``<scope-name>/<reader-group-name>`` |READ |-|``getReaderGroup``| 
|15.| List scaling events of a stream |  ``<scope-name>/<stream-name>`` |READ |-|``getScalingEvents``| 
|16.| List current stream segments | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``getCurrentSegments`` | -|
|17.| List stream segments | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``getSegments`` | -|
|18. | List segments following| ``<scope-name>/<stream-name>``| READ | ``getSegmentsImmediatlyFollowing``|-|
|19.| List segments between | ``<scope-name>/<stream-name>``| READ | ``getSegmentsBetween``|-|
|20.| Scale (a stream) | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``scale``|-|
|21.| Check scale status | ``<scope-name>/<stream-name>`` | READ | ``checkScale``|-|
|22.| Get URI for segment | ``<scope-name>/<stream-name>`` | READ | ``getURI``|-|
|23.| Is Segment valid | ``<scope-name>/<stream-name>`` | READ | ``isSegmentValid``|-|
|24.| Is stream cut valid | ``<scope-name>/<stream-name>`` | READ | ``isStreamCutValid``|-|
|25.| Create a transaction | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``createTransaction``|-|
|26.| Commit transaction | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``commitTransaction``|-|
|27.| Abort transaction | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``abortTransaction``|-|
|28.| Ping transaction | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``pingTransaction``|-|
|29.| Check transaction state | ``<scope-name>/<stream-name>`` | READ | ``checkTransactionState``|-|  
|30.| Get delegation token | ``<scope-name>/<stream-name>`` | READ_UPDATE | ``getDelegationToken``|-|