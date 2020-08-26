**Status:** Early Draft

**Table of Contents:**

- [Motivation](#motivation)
- [Analysis](#analysis)
- [Proposed Changes](#proposed-changes)
  * [I. Reduce permissions required for methods returning delegation tokens to `read`](#i-reduce-permissions-required-for-methods-returning-delegation-tokens-to--read-)
  * [II. Distinguish between required and target permissions when generating delegation tokens](#ii-distinguish-between-required-and-target-permissions-when-generating-delegation-tokens)
  * [III. Do not require the same level of permissions for internal streams](#iii-do-not-require-the-same-level-of-permissions-for-internal-streams)
- [References](#references)

# Motivation

Today, reading from a stream requires `write` permissions. Moreover, reads require those permissions for various resources. 

To make the above points tangible, let's consider an example scenario. Say, you have a reader group application `PriceChangeCalculator` that needs to read data from a stream `StockPriceUpdates` in `MarketData` scope. The application will need to be run using an account that has write permissions (`READ_UPDATE`) to these resources: 

* `MarketData` (the scope)
* `MarketData/StockPriceUpdates` (the stream)
* `MarketData/_RGPriceChangeCalculator` (the internal stream for the reader group)
* `MarketData/_MARKStockPriceUpdates` (the internal stream where watermarks for the stream are emitted)

This is problematic in at least three respects. 

*Firstly*, it is plain counterintuitive that reading data from a stream requires `write` - not `read` - permissions. 

*Secondly*, write permissions provide broader permissions to the account than what is warranted for reads. For example, write permissions to the stream `MarketData/StockPriceUpdates` not only enables the user account to read data from the stream, but also allows it to:
1. Update the stream's configuration
2. Delete the stream
3. Write data to the stream
So, providing the user write permission to the stream violates the "principal of least privilege". 

*Thirdly*, reads not only require access to the scope and the stream, but also to internal streams used for storing reader group states and watermarks. This aspect exposes internal abstractions to the admin/operator. For example, when using the Password Auth Handler, the admin shall need to configure the following Access Control List (ACL) to the user account: 

```
MarketData,READ_UPDATE;MarketData/StockPriceUpdates,READ_UPDATE;
MarketData/_RGPriceChangeCalculator,READ_UPDATE;MarketData/_MARKStockPriceUpdates,READ_UPDATE
```
The admin/operator could use wildcard characters to simply the ACL as shown below, but this ACL provides even broader permissions to the user. 
```
MarketData,READ_UPDATE;MarketData/*,READ_UPDATE;
```


# Analysis

Why does reading data from a stream require write permissions? Here are a few technical reasons: 

|S. No. | Resource | Example | Why is the permission needed for the resource? |
|:-----:|:--------:|:--------:|:------------------------------------------------|
| 1. | The scope | `MarketData` | Creating a reader group (RG) requires creation of internal streams, which in turn require write access to the scope.|
| 2. | The stream | `MarketData/StockPriceUpdates` | `getSegments` call to Controller requires write permissions. That call is invoked in the read path, for fetching the segments of the stream for reading. Fetching delegation tokens from the server via the Controller's `getDelegationToken` operation also requires this permission. |
| 3. | The internal stream for the reader group | `MarketData/_RGPriceChangeCalculator` | `getCurrentSegments` call to Controller requires write permissions. In the read path, that call is invoked for this internal stream.  |
| 4. | The internal watermark stream for the stream  | `MarketData/_MARKStockPrices` | `getCurrentSegments` call to Controller requires write permissions. In the read path, that call is invoked for this internal stream. |

# Proposed Changes

The following sub-sections describe the proposed changes. 

## I. Reduce permissions required for methods returning delegation tokens to `read`

The following Controller gRPC operations require the caller to possess `write` (`READ_UPDATE`) permissions, today. All three return delegation tokens, and are invoked for both read/writes. 

1. `getDelegationToken(StreamInfo) returns (DelegationToken)`
2. `getCurrentSegments(StreamInfo) returns (SegmentRanges)`
    ```
    message SegmentRanges {
        repeated SegmentRange segmentRanges = 1;
        string delegationToken = 2;
    }
    ```
3. `getSegments(GetSegmentsRequest) returns (SegmentsAtTime)`
   ```
   message SegmentsAtTime {
      message SegmentLocation {
         ...
      }
      repeated SegmentLocation segments = 1;
      string delegationToken = 2;
   }
   ```

Reducing their permission to `read` will enable readers to read data with read-only permissions. As we'll see in the next sub-section, doing this throws up another problem. 

## II. Distinguish between required and target permissions when generating delegation tokens 

Let's first distinguish between two different types of permission that apply to the three Controller gRPC operations mentioned in the previous section: 

1. The "required permission": The permission that is required for authorizing the call. The required permission is pre-configured on the server. 
2. The "target permission": The permission that the caller wants the Controller to assign it on the delegation token for the given stream. The desired permission in this case comes from the caller. 

The previous sub-section #A was about changing the "required permission" to `read`. However, doing that throws up a different problem: the "target permission" and the "required permission" are both the same for those operations. So, reducing the required permissions to `read` will result in the delegation tokens having `read` permissions assigned to the bearer. While reads will work, writes will fail, as appends to segments require write permissions. 

The solution is to distinguish the two types of permsisions. The three operations can be enhanced to take the target permission as input too, and to use it for authorization and delegation token generation. In the absence of the target permission, the required permission `read` can be used for authorization. 

The existing `StreamInfo` message can be modified to include the target permission. That'll cover the first two operations `getDelegationToken` and `getCurrentSegments`. 

   ```
   message StreamInfo {
       string scope = 1;
       string stream = 2;
       
       // New parameter
       string targetPermission = 3 [default = "READ"];
   }
   ```
Since, the `GetSegmentsRequest` request message includes `StreamInfo` internally, the third operation `getSegments` can is also covered. 


## III. Do not require the same level of permissions for internal streams 

Currently, internal sreams created for reader groups and watermarking are authorized exactly the same way as normal streams in both read and write paths. For example, when a reader group is setup on the client-side, an internal stream of the form `scopeName/_RGreaderGroupName` is created. Stream creation requires write permissions on the scope, which is problematic for read-only clients. Similarly, the readers publish state to the `_RG` stream, which requires write permissions on the stream. 

The solution is to treat these internal streams differently, w.r.t. authorization. Operations that require write permissions for the stream, should require only read permissions for the internal streams. The downside from a security perspective, is that internal streams can be updated with data using a user account that has read-only permissions. That might not be a big problem for these reasons: 

1. Client applications cannot deal in internal streams directly. The client API prevents them from doing so. That doesn't entirely prevent all security attacks through the internal stream vector, but it does make it harder to compromise it.
2. Even with read permissions, client applications must be authenticated and have explicit permissions on the internal streams to compromise them. Besides, audit logging can be used to identify potential attempts to compromise them. 


# References

1. Versioning gRPC Services https://docs.microsoft.com/en-us/aspnet/core/grpc/versioning?view=aspnetcore-3.1