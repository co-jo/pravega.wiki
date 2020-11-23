## Motivation

One of the many challenges in distributed computing environments is determining whether a particular, or group of components
are considered 'healthy' -- i.e in an operable state and able to perform its expected duties. Many container orchestration
systems provide first-class support for various health related mechanisms. For example:

* Kubernetes has the notion of readiness, startup and liveness probes <sup>1</sup>.
* Marathon (Mesosphere) provides health checks at different levels of abstraction <sup>2</sup>.
* Docker Swarm implements a more primitive version of (container) health checking via attaching a shell command
to be run at regular intervals <sup>3</sup>.

As of writing this document (11/10/2020) there is no first class support for any similar mechanisms. If a majority of SegmentStore
instances (containers) are in an `Error` state, the health of a Pravega Deployment (`PravegaCluster`) can be reasoned about indirectly,
but there is no interface relaying this information to the orchestration system.

A HealthCheck service not only hopes to bridge this gap, but also allow the core components of Pravega to provide their own
idiomatic logic to determine the health status of the component, as well as exporting any health related information.
This information will allow us to gain further insight to the status of any given component and if necessary, provide 
more advanced lifecycle logic.

## Summary

This document will cover the following areas:

##### Health Service Framework
* Feature Goals
* Architecture
* Class Overview
* Integration
* Concerns


## Feature Goals
Pravega can in principle be run on any orchestration system, but only gives first class support to Kubernetes based systems.
As a result of this, some of the design decisions have been inspired by certain Kubernetes concepts but is in no way tied
to any specific implementation.

Expanding upon what has already described in the [Motivation](#motivation) section, the following will provide more concrete
feature goals of this Health Service.

* *Readiness Endpoint* - A readiness endpoint will describe if the component can be considered 'ready'. A pod should be marked
as 'ready' if is capable of processing requests, and should receive traffic from Kubernetes.
* *Liveness Endpoint* - A liveness endpoint determines if the component is either 'alive' or not. A component that is *not*
alive should be attempted to be restarted (replaced) by Kubernetes.
* *Details Endpoint* - The information provided by this endpoint is not used to make certain lifecycle decisions, but is instead
a means to export information that the service believes is relevant to assessing the health of the component.
* *Flexible Aggregation Logic* - A component (logic or concrete) may have one or more sub-components that provide their own health status. 
The logic defining whether something (in the aggregate) is considered healthy can not be static. Various aggregation rules should
be defined.
* *Pull Mode* - In order to minimize the cost of this framework, we should (ideally) only query each of the components when explicitly
requested by the client. However this introduces complications with introducing stale data.
* *Automatic Registration* - It should be as easy as possible to integrate any one of the Pravega components (and it's sub-components) 
with the `HealthService`. A client will at a minimum have to define the information (`Details`) it wants to export and the logic defining
the `readiness` and `liveness` of the component. Once defined, the service should automatically pick up this health monitor.
* *Serialization/Deserialization* - The data aggregated and exported by the service should provide both machine and human readable
formats.

## HealthService (Framework) Class/Interface Overview

* `Health`: This class is the result of performing a `health` check on a given component. It is the object deserialized into JSON
used to serve the various health related requests.
    * `Status`: An enumeration of all the different health states a component can be in.
    * `Details`: An optional object (map) that allows a `HealthIndicator` to register a `Supplier` to a key of type `String`. The `Supplier` supplies
    any arbitrary type (`Object`) but is expected that the `toString` of said `Object` will have a meaningful human-readable representation.
    

* `HealthContributor`:  An interface used to convey that some component provides a `Health` object to be used.
    * `HealthIndicator`: An abstract class that serves as the main interface between the `HealthService` and some client. Logically
    a `HealthIndicator` is what performs the *actual* health check on client components and generates the data used during aggregation.
    * `CompositeHealthContributor`: Unlike a `HealthIndicator`, it does not generate new data, but acts as a container for
    other `HealthContributors`. As a result, a `StatusAggregator` is required to reconcile all the `Status` objects and reduce
        them into one.
    * `HealthComponent`: The extending class of `CompositeHealthContributor`. A `HealthComponent` is a logically defined contributor
    that can be used to group both `HealthIndicator` and other `HealthComponent` in order to define some hierarchical/tree-like structure.
       * The `HealthComponent` exists to help prevent cyclic relations between `HealthContributor`s.
       * `Health` object generation is recursive; `health()` is called on each of its dependencies which will then aggregate the result(s) using its 
       supplied `StatusAggregator`. 

* `ContributorRegistry`: Performs the registration and removal of `HealthContributor` objects. It also maintains references to each `HealthContributor` actively registered, as well as the relations between `HealthComponent`(`CompositeHealthContributor`) and other `HealthContributor`s.
    * The `ContributorRegistry` makes no distinction between `HealthIndicator` objects and `HealthComponent`, therefore the id (`String name`) must be unique.
* `HealthService`: The top level interface which encapsulates all the operations needed to
run the various health related duties.
    * `HealthEndpoint`: (No current implementation) The `HealthEndpoint` will provide the abstraction layer between an importing service and how it exposes the underlying health information.
    * `HealthSerializer`: (No current implementation) The serializer that will accompany implementers of the `HealthEndpoint`.

* `HealthConfig`: Defines a builder like pattern, used to define (and validate) a structured hierarchy for the various `HealthContributor` and `HealthComponent`. It is validated to ensure that there are no cyclic references.
* `HealthProvider`: Very similar to the approach used by the metrics framework (`MetricsProvider`). This provides access to the *SINGLETON* `HealthService` object (Note: Which is now attempting to be phased out).
    * **Concern**: Because singleton services complicate object initialization and reduce testability this approach is not ideal, but is currently used to simplify the client registration process. Alternative approaches particularly welcome for this area.


## Architecture/Design Overview

At a high level this service is very simple: `HealthComponents` are mappings defined at instantiation time which can be used to group `HealthIndicator` objects.
A `HealthIndicator` (which carries out individual user-defined health queries) is registered under some `HealthComponent` and aggregates their results. This aggregation creates a `Health` object representing the state of the `HealthComponent`.

These processes are made available via a *singleton* `HealthService` instance. A singleton service should help simplifying the `HealthIndicator` registration process.

`Health` information is gathered and aggregated upon each client request, and or performed at regular intervals.

```
                           ┌───────── health() ──────────┐
                           │                             │
                           │                             ▼
  ┌────────────────────────┼────────────────────── HealthService ───────────────────────────────────────────────┐
  │                        │                             │                                                      │
  │      ┌───────────HealthDaemon────────────┐           │  ┌──────────── HealthComponent (ROOT)────────────┐   │░░
  │      │                 │                 │           │  │                                               │   │░░
  │      │                                   │           │  │  HealthIndicator ─┐                           │   │░░
  │      │       scheduleAtFixedRate() ──────┼───────────┘  │                   │ (4)                       │   │░░
  │      │                                   │              │        ...        │ ───> StatusAggregator ─ ┐ │   │░░
  │      │                                   │   ┌─────────>│                   │                           │   │░░
  │      │                                   │   │          │  HealthIndicator ─┘                         │ │   │░░
  │      └───────────────────────────────────┘   │ (3)      │                                               │   │░░
  │                                              │          └─────────────────────────────────────────────┼─┘   │░░
  │     ┌────────── HealthContributorRegistry ───┼─────┐       │                                                │░░
  │     │                                        │     │       │    ┌──────────────────────────────────┐  │     │░░
  │     │  ROOT <HealthComponent──────────  health()   │       ├────│ HealthComponent (One)            │        │░░
  │     │                ▲                   │   ▲     │       │    └──────────────────────────────────┘  │     │░░
  │     │                │                             │  {id} │    ┌──────────────────────────────────┐        │░░
  │     │  Map<String, HealthComponent>      │   │     │       ├────│ HealthComponent (Two)            │<─│─ ─  │░░
  │     │ ┏                            ┓               │       │    └──────────────────────────────────┘     │  │░░
  │     │ ┃            <K:V>           ┃     │   │     │       │    ┌──────────────────────────────────┐  │     │░░
  │     │ ┃             ...            ┃               │       └────│ HealthComponent (Three)          │     │  │░░
  │     │ ┃            <K:V>           ┃     │   │     │            └──────────────────────────────────┘  │     │░░
  │     │ ┗                            ┛               │                                                     │  │░░
  │     └────────────────────────────────────┼───┼─────┘                                                  │     │░░
  │                      ▲                        ─ ─ ── ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │  │░░
  │                      │                   │                                                                  │░░
  │                      └──────────(2)─────────────────────────────────────────┐                            │  │░░
  │                                          │                                  │                               │░░
  │                                                                             │                            │  │░░
  │          ┌─────────────────────────────── HealthEndpointInterface ──────────┴───────────────────┐        │  │░░
  │          │                                                                                      │           │░░
  │          │   * health(boolean details, String id)          * readiness(String id)               │        │  │░░
  │          │   * liveness(String id)                         * status(String id)                  │           │░░
  │          │   * details(String id)                          * components(String id)              │        │  │░░
  │          │                                                                                      │           │░░
  │          └──────────────────────────────────────────────────────────────────┬───────────────────┘        │  │░░
  │                                          │                                  │                               │░░
  │                                                                             │                            │  │░░
  └──────────────────────────────────────────┼──────────────────────────────────┼───────────────────────────────┘░░
    ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░
    ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
                                                                                │                            │
                                             │                                  │
                                                ┌───────────────────────── Controller ───────────────────────┼───┐
                                             │  │                                                                │
                                 (5)            │                                                            │   │
                                             │  │   ┌───── HealthComponentEndpoint - / ────┐                     │
                        ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │   │                                      │                 │   │
                                                │   │ * /readiness/{id} * /health/{id}     │                     │
                        │                       │   │ * /liveness/{id}  * /status/{id}     │                 │   │
                                                │   │ * /details/{id}                      │                     │
                        │                       │   │                                      │                 │   │
                                                │   └──────────────────────────────────────┘                     │
                        │                       │                                                            │   │
                                                │   ┌────────── HealthEndpoint - / ─────────┐                    │
                        │                       │   │                                       │                │   │
                                                │   │ * /details   * /health                │                    │
                        │                       │   │ * /readiness * /components            │                │   │
                        ▼                       │   │ * /liveness  * /status                │                    │
  ╭──────────────────────────────────────────╮  │   │                                       │                │   │
  │ ○ ○ ○ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│  │   └───────────────────────────────────────┘                    │
  ├──────────────────────────────────────────┤  │                                                            │   │
  │ $ curl .../status                        │  │    /////////////////////////////////////////////////////       │
  │                                          │  │                                                            │   │
  │  {                                       │  │    HealthService service;                                      │
  │      "status": "UP"                      │  │                                                            │   │
  │  }                                       │  │   * register(...)                                              │
  │                                          │  │   * health(...)                                            │   │
  │ $                                        │  │                                             defines            │
  │                                          │  │                                                            │   │
  │                                          │  │   HealthComponentConfig config;   ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─    │
  │                                          │  │                                                                │
  │                                          │  │  * HealthComponentConfig.builder()                             │
  │                                          │  │     .define("component-one", StatusAggregatorImpl.MAJORITY)    │
  │                                          │  │     .define("component-two", StatusAggregatorImpl.ANY)         │
  └──────────────────────────────────────────┘  │     .define("component-three", StatusAggregatorImpl.UNANIMOUS) │
                        │                       │     .build();                                                  │
                        │                       │                                                                │
                        │                       │                                                                │
                        │                       └────────────────────────────────────────────────────────────────┘
                        │                                                        ▲
                        └────────────────────────────────────────────────────────┘

                                                  GET (1)
```

## Design Philosophy
Some of the decisions made have been based in some of the following principles:
* `HealthComponent` objects describe a high level structure (hierarchy) about the make-up of the components used to arrive at a health decision. This structure should ***not*** be dynamic and therefore `HealthComponent` objects should *only* be registered, but not removed.

    It makes little sense (in an abstract way) to define some method used to gauge the health of a system and then be able to manipulate them at will. If we think of them as requirements for health, we are changing contract we originally imposed. This would then also complicate matters for any outside observers monitoring the health of this system.

    Founded on the above, `HealthConfig` is viewed as a way to define this contract. The `HealthComponent` objects must be defined ahead of time but the individual `HealthIndicator` can (currently) be registered to a `HealthComponent` on the fly. 
    * This partially contradicts my statements above, but is as such due to uncertainty in the best way to register these 'workers'.
    * Some flexibility in `HealthIndicator` registration is necessary due to the dynamic nature of distributed environments.


## Interfacing with the Health Service

#### **HealthService Startup**
Referencing the `HealthServiceImpl` class initialize a *singleton* `HealthService` that will be used as the interface to initializing the `HealthService`. 

#### **HealthIndicator Creation & Registration**
Once the `HealthService` has started, the client can begin to register `HealthIndicator` objects. The best way to register these is *still under consideration* but currently one would create a sub-class that `extends HealthIndicator` and implements the `doHealthCheck` function, which performs the 'real' health check functions.
* Currently you must explicitly register via `HealthService.register(...)` but ideally this process would be automatic.
* Another approach to try instead of using a nested class is to instead refactor the `HealthIndicator` as a functional interface.

Using a contrived example (the `Throttler` class was chosen for no particular reason), one of the ways to register a `HealthIndicator`:

```java
import io.pravega.shared.health.HealthProvider;

class Throttler implements ..., ... {

    Throttler(...) {
        HealthProvider.getHealthService().register(new ThrottlerHealthIndicator("segmentstore-throttler"));
    }

    ...

    class ThrottlerHealthIndicator extends HealthIndicator {
        void doHealthCheck(Health.HealthBuilder builder) throws Exception {
            if (currentDelay.get().remaining.getRemaining().getSeconds() >= ARBITRARY_CUTOFF) {
                build.status(Status.WARNING);
            } else {
                build.status(Status.UP);
            }
            details.put("delay-remaining-seconds", currentDelay.get().remaining.getRemaining().getSeconds());
            build.alive(true);
            build.ready(true);
        }
    }

}
```

Assuming the SegmentStore had a HTTP server with the following endpoint `/health/{id}`: This would generate the following `Health` JSON as a response:

```
{
    "name": "segmentstore-throttler",
    "status": "WARNING",
    "readiness": "true",
    "alive": "true",
    "details": {
        "delay-remaining-seconds": "${ARBITRARY_CUTOFF+1}"
    }
}
```
## Client API

The `HealthEndpoint` defines (will) a contract that an implementer of a `HealthService` must provide. The exact interface is not final, but will require the following functionality be implemented. For the purposes of this PDP, let us assume that a client will expose each function as a *REST Endpoint* (using JSON serialization):

* `health() - /health`: Returns the serialization of the service wide `Health` object.

```
{
    "name": ".*",
    "status": "UP|DOWN|WARNING|UNKNOWN",
    "readiness": "true|false",
    "liveness": "true|false",
    "children": [
        {}
    ],
    "details": {
        "key": "value",
        //...
        "key": "value"
    }
}
```

This `Health` serialization is recursive -- if specified, the `children` property contains a `Health` serialization for each `HealthContributor` registered as a dependency of the top level `HealthContributor`.

* `()readiness - /health/readiness`: Provides the *readiness* status as defined by the `Health` result.

```
{
    "readiness": "true|false",
}
```
* `()liveness - /health/liveness`: Provides the *liveness* status as defined by the `Health` result.

```
{
    "liveness": "true|false",
}
```
* `()components - /health/components`: The list of `HealthContributor` (`HealthComponent`) objects that are used to build the `Health` result. This would return the name of each entry in the `children` array.

```
{
    [
        "cache-manager",
        "storage-writer",
        ...
        "durable-log"
    ]
}
```

* `()details - /health/details`: Fetches the results of the `Details` object added to the `HealthIndicator`.

```
{
    "details": {
        "key": "value"
    }
}
```

Each of these routes should also accept an *id* parameter which requests the result for any specific `HealthContributor`.


## Areas of Concern

The following areas are places where the exact direction that should be taken is unclear, work has yet to be done, or some particular challenges that have been presented.

* As noted above, the SINGLETON approach used by the `HealthProvider` is not ideal.
    * A SINGLETON is used to make `HealthIndicator` registration as easy as possible, but..
    * Reduces testability due to shared state between tests and complicates parallel testing.
    * Complicates proper initialization of the `ContributorRegistry`.
* `HealthConfig`:
    * The first concern is related to the format in which this is defined.
    * Secondly, it is not clear if it beneficial in the first place. It complicates the initialization process (ensuring this config is materialized within the `ContributorRegistry`) and may not be necessary.
* Improve graceful shutdown/cleanup of resources (`@AutoClosable`).
* 

## References

1. https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
2. https://mesosphere.github.io/marathon/docs/health-checks.html
3. https://docs.docker.com/engine/reference/builder/#healthcheck
4. https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-features.html#production-ready-health
5. https://github.com/spring-projects/spring-boot (Much inspiration was taken from spring-boot, however most similarities end at the naming conventions.)
