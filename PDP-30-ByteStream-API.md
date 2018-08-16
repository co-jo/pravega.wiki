# Motivation
Today we build all of our APIs independently. Ideally we would be able to take a layered approach so that we don't have to construct every possible way to use Pravega's constructs but rather expose them at a lower level so they are easier to build infrastructure on. 

# Goal
The Goal is to provide a way to stream bytes in and out of a segment without any framing or demarcation of events.

The byte oriented API provides a way to write data to Pravega without writing events. It presents an interface of a `InputStream` and an `OutputStream`. Data written in this way is not framed or interpreted by Pravega. So there are no length headers or event boundries. As such byte offsets into the stream are meaningful and directly exposed.

This API is very low level, and does not provide a lot of value on it's own, as one can always write bytes to a normal Pravega stream or directly to the Tier-2 store without involving Pravega at all. It's value comes in being combined with other Pravega constructs, because it can act a building block for more sophisticated components. 

# non-goals
This is not attempting to tackle stream algebra or other forms of data manipulation.
It does not propose any particular way to deal with more than a single segment. As such scaling and transactions are out of scope.

# Method
The implementation would proceed in three steps.
1. The Serialization of `Event` inside of an `Append` object would be moved up into the constructor of append when it is invoked by the client when passing a `PendingEvent`. 

This enables the wire protocol to send appends that don't have any wrapping headers without changing the protocol itself.

2. Making changes to the internal implementation need to add support for the new APIs.

3. Add the new APIs and their impls and tests.

# API changes
Two new APIs would be added on the `ClientFactory`.
For writing data
```java
    @Beta
    ByteStreamWriter createByteStreamWriter(String streamName, long segmentId);

```
For reading data
```java
    @Beta
    ByteStreamReader createByteStreamReaders(String streamName, long segmentId);
```
Each of these is presumed to work with an existing segment, and returns new classes listed below.

It is an open question if we want to pass long for the `segmentId` or if we should use some wrapper like an explicit Segment object.

# Wire protocol changes
None.

# Compatibility
New APIs would be marked Beta. No changes should be needed to existing APIs.

# Client changes
The client would add a new reader and writer Interface. As well as change where the serialization of Event occurs relative to Append. Currently an Append is constructed from a `PendingEvent` and passed to `CommandEncoder` which extracts the data from the Append and wraps it in an Event to write that earlier. The change would be to move this logic higher up in the call stack so that it happens above the `SegmentOutputStream` level. One way to do this would be to do this at the time the `PendingEvent` is constructed by placing an Event inside of it rather than a raw byte buffer and have two different constructors, one which directly takes the `byteBuffer`. It is this later API that would be used by the new class `ByteStreamWriterImpl`.

## Changes on the writer side
A new abstract class would be created `ByteStreamWriter` and it would have a corresponding implementation class.
(Unfortunately it needs to be an abstract class and not an interface because `OutputStream` is a class)
```java
public abstract class ByteStreamWriter extends OutputStream {

    public abstract long getOffset();
    
    public abstract void write(ByteBuffer src) throws IOException;
    
    @Override
    public abstract void write(byte b[], int off, int len) throws IOException;
    
    @Override
    public abstract void close();
    
    /**
     * blocking
     */
    @Override
    public abstract void flush() throws IOException;

    public abstract CompletableFuture<Void> flushAsync();
    
    /**
     * blocking
     */
    public abstract long fetchPersistedOffset();
    
}
```
Most of these methods extend the Java's existing OutputStream class. The reason for this choice is that it provides compatibility with a LOT of existing functions. What's more it is a simple interface and does not preclude us from writing asynchronously as writes are not guaranteed until flush() or close() return successfully. 

## Changes on the reader side
A new abstract class `ByteStreamReader` would be added an a corresponding implementation provided.
(Unfortunately it needs to be an abstract class and not an interface because `InputStream` is a class)
```java
public abstract class ByteStreamReader extends InputStream implements AsynchronousChannel, AutoCloseable {
    
    /**
     * Returns a future that will be completed when there is data available to be read.
     */
    public abstract CompletableFuture<Integer> onDataAvailable();

    abstract long getOffset();
    
    abstract void jumpToOffset(long offset) throws InvalidOffsetException;
    
    @Override
    public abstract int available();
    
    /**
     * Don't call this. It is very wasteful.
     */
    @Override
    public abstract int read() throws IOException;
    
    /**
     * will only block if {@link #available()} is 0.
     */
    @Override
    public abstract int read(byte b[]) throws IOException;
    
    /**
     * will only block if {@link #available()} is 0.
     */
    @Override
    public abstract int read(byte b[], int off, int len) throws IOException;
    
    /**
     * non-blocking but future reads may fail if the provided offset is off the end of the stream.
     */
    @Override
    public abstract long skip(long n);
    @Override
    public abstract void close();
    @Override
    public abstract void mark(int readlimit);
    @Override
    public abstract void reset() throws IOException;
    @Override
    public abstract boolean markSupported();    
}
```
Similar to `ByteStreamWriter` this is chosen to implement `InputStream` as a LOT of code uses and expects this interface. 
However unlike `OutputStream` this interface cannot be implemented in a purely non-blocking way. So a method `onDataAvailable()` is added. This method works in conjunction with the existing method `available()` which tells applications how many bytes can be read without blocking. The problem with just using `available()` is that if the value returned is zero applications don't have a way to be notified when the value becomes non-zero. `onDataAvailable()` is intended to solve this, by allowing the application to pass in a future that will be completed when data becomes available for read. (Or immediately if there already is some.)

Besides this one method the only thing not directly derived from the `InputStream` interface are `getOffset()` and `jumpToOffset()` which simply provide a way to move in the stream. It is actually an open question if these are needed as the interface already provides `skip()`, `mark()`, and `reset()` which were intended for this purpose. However they aren't very well designed as `skip()` does not allow for backwards traversal, so if the application did not `mark()` a position or marked one after the point they want to go back to there is no way to get back to that position without recreating the object. It is also commonly the case that `mark()` is not supported hence the `markSupported()` method. So many developers as simply not accustomed to using it. 

# Server side changes
None.

# Transactions
Explicitly out of scope.

# Open questions
* Do we need `jumpToOffset()` on the reader. See above.
* Should we take any special measures to prevent users from writing data to a stream that is being used by a normal reader? If they attempt to do so and are not writing event headers (a length) then the receiving reader will crash and not be able to recover.
* Should we move the API to construct these objects off of the `ClientFactory` like we did for batch reads and writes until the API is stabilized.
* Should users be referring to the segment by it's long when creating the reader / writer or do we want to use a Segment class.