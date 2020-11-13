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
* Integration
* REST API
* Concerns & Challenges

##### Health Service

* ...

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
The logic defining whether something (in the aggregate) is considered healthy can not be static. Various Aggregration rules should
be defined.
* *Pull Mode* - In order to minimize the cost of this framework, we should (ideally) only query each of the components when explicilty
requested by the client. However this introduces complications with introducing stale data.
* *Automatic Registration* - It should be as easy as possible to integrate any one of the Pravega components (and it's sub-components) 
with the `HealthService`. A client will at a minimum have to define the information (`Details`) it wants to export and the logic defining
the `readiness` and `liveness` of the component. Once defined, the service should automatically pick up this health monitor.
* *Serialization/Deserializaton* - The data aggregated and exported by the service should provide both machine and human readable
formats.

## HealthService (Framework) Class/Interface Overview

* `Health`: This class is the result of performing a `health` check on a given component. It is the object deserialized into JSON
used to serve the various health related requests.
    * `Status`: An enumeration of all the different health states a component will be in.
    * `Details`: 
* `HealthContributor`:  An interface used to convey that some component provides a `Health` object to be used.
    * `HealthIndicator`: An abstract class that serves as the main interface between the `HealthService` and some client. Logically
    a `HealthIndicator` is what peforms the *actual* health check on client components and generates the data used during aggregation.
    * `CompositeHealthContributor`: Unlike a `HealthIndicator`, it does not generate new data, but acts as a container for
    other `HealthContributors`. As a result, a `StatusAggregator` is requried to reconcile all the `Status` objects and reduce
        them into one.
    * `HealthComponent`: The extending class of `CompositeHealthContributor`. A `HealthComponent` is a logically defined contributor
    that can be used to group both `HealthIndiactor` and other `HealthComponent` in order to define some hierarchical/tree-like structure.
       * The `HealthComponent` exists to prevent cyclic relations between `HealthContributor`s.

* `ContributorRegistry`: Performs the registration and removal of `HealthContributor` objects. It also maintains references to each `HealthContributor` actively registered, as well as the relations between `HealthComponent`(`CompositeHealthContributor`) and other `HealthContributor`s.
* `HealthService`: The top level interface which incapsulates all the operations needed to
run the various health related duties.
    * `HealthServer`: The interface which defines operations to start, initialize and stop an HTTP server.
    * `HealthEndpoint`: The route defintions used to query health information from the  default component (`ROOT_COMPONENT`).
    * `HealthComponentEndpoint`: Similar to above, but the `HealthComponent` to query is configurable.

* `HealthServiceConfig`: Uses the `ConfigBuilder` to create a basic service level config.
* `HealthComponentConfig`: Defines a builder like pattern, used to define (and validate) a structured hierachy for the various `HealthContributor` and `HealthComponent`. It is validated to ensure that there are no cyclic references.

## Architecture/Design Overview

At a high level this service is very simple: `HealthComponents` are mappings defined at instantiation time which can be used to group `HealthIndicator` objects.
A `HealthIndicator` (which carries out individual user-defined health queries) is registered under some `HealthComponent` and aggregates their results. This aggregation creates a `Health` object representing the state of the `HealthComponent`, made available via a HTTP server.

These processes are made available via a *singleton* `HealthService` instance. A singleton service should help simplifying the `HealthIndicator` registration process.

`Health` information is gathered and aggregated upon each client request, or performed at regular intervals if specified in the `HealthServiceConfig`.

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
      │      │                                   │              │        ...        │◍───▶ StatusAggregator ─ ┐ │   │░░                                                                      
      │      │                                   │   ┌─────────▶│                   │                           │   │░░                                                                      
      │      │                                   │   │          │  HealthIndicator ─┘                         │ │   │░░                                                                      
      │      └───────────────────────────────────┘   │ (3)      │                                               │   │░░                                                                      
      │                                              │          └─────────────────────────────────────────────┼─┘   │░░                                                                      
      │     ┌────────── HealthContributorRegistry ───┼─────┐       │                                                │░░                                                                      
      │     │                                        │     │       │    ┌──────────────────────────────────┐  │     │░░                                                                      
      │     │  ROOT <HealthComponent──────────  health()   │       ├────│ HealthComponent (ReadIndex)      │        │░░                                                                      
      │     │                ▲                   │   ▲     │       │    └──────────────────────────────────┘  │     │░░                                                                      
      │     │                │                             │  {id} │    ┌──────────────────────────────────┐        │░░                                                                      
      │     │  Map<String, HealthComponent>      │   │     │       ├────│ HealthComponent (Durable Log)    │◀ ┼ ─ ─ ┼░─ ─ ─                                                                  
      │     │ ┏                            ┓               │       │    └──────────────────────────────────┘        │░░   │                                                                  
      │     │ ┃            <K:V>           ┃     │   │     │       │    ┌──────────────────────────────────┐  │     │░░                                                                      
      │     │ ┃             ...            ┃               │       └────│ HealthComponent (StorageWriter)  │        │░░   │                                                                  
      │     │ ┃            <K:V>           ┃     │   │     │            └──────────────────────────────────┘  │     │░░                                                                      
      │     │ ┗                            ┛               │                                                        │░░   │                                                                  
      │     └────────────────────────────────────┼───┼─────┘                                                  │     │░░                                                                      
      │                      ▲                        ─ ─ ── ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─      │░░   │                                                                  
      │                      │ GET (2)           │                                                                  │░░                                                                      
      │                      │                                                                                      │░░   │                                                                  
      │     ┌────────────────┴─────── HealthServer - http://<>/:10090 (Grizzly HTTP)─────────────────────────┐      │░░                                                                      
      │     │                                                                                                │      │░░   │                                                                  
      │     │   ┌──────── HealthEndpoint - / ────────┐   ▐   ┌─────── HealthComponentEndpoint - / ───────┐   │      │░░                                                                      
      │     │   │                                    │   ▐   │                                           │   │      │░░   │                                                                  
      │     │   │  * /details                        │   ▐   │  * /details/{id}                          │   │      │░░                                                                      
      │     │   │  * /readiness                      │   ▐   │  * /readiness/{id}                        │   │      │░░   │                                                                  
      │     │   │  * /liveness                       │   ▐   │  * /liveness/{id}                         │   │      │░░                                                                      
      │     │   │  * /status                         │   ▐   │  * /status/{id}                           │   │      │░░   │                                                                  
      │     │   │  * /components                     │   ▐   │  * /health/{id}                           │   │      │░░                                                                      
      │     │   │  * /ping                           │   ▐   │                                           │   │      │░░   │                                                                  
      │     │   │  * /health                         │   ▐   │                                           │   │      │░░                                                                      
      │     │   │                                    │   ▐   │                                           │   │      │░░   │                                                                  
      │     │   └────────────────────────────────────┘   ▐   └───────────────────────────────────────────┘   │      │░░                                                                      
      │     │                      ▲            │                                                            │      │░░   │                                                                  
      │     └──────────────────────┼─────────────────────────────────────────────────────────────────────────┘      │░░                                                                      
      │                            │            │                                                                   │░░   │                                                                  
      └────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┘░░                                                                      
        ░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░░░░░░░░│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   │                                                                  
        ░░░░░░░░░░░░░░░░░░░░░░░░░░░│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░                                                                      
                                   │            │                                           ▲                             │                                                                  
                                   │(1)           (5)                                       │                                                                                                
        Client                     │            ▼                                           │   imports;                  │                                                                  
       ╭───────────────────────────┴──────────────╮                                         │                                                                                                
       │ ◎ ○ ○ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│                                         ◆                             │                                                                  
       ├──────────────────────────────────────────┤    ┌─────────────────────────────── SegmentStore ──────────────────────────────┐                                                         
       │ $ curl .../status                        │    │                                                                  │        │                                                         
       │                                          │    │  HealthService service;                                                   │                                                         
       │  {                                       │    │                                                                  │        │                                                         
       │      "status": "UP"                      │    │   * register(...)                                                         │                                                         
       │  }                                       │    │   * health(...)                                                  │        │                                                         
       │                                          │    │                                                                           │                                                         
       │ $                                        │    │                                                                  │        │                                                         
       │                                          │    │  HealthComponentConfig config;  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─         │                                                         
       │                                          │    │                                                                           │                                                         
       │                                          │    │    * HealthComponentConfig.builder()                                      │                                                         
       │                                          │    │       .define("read-index", StatusAggregatorImpl.MAJORITY)                │                                                         
       │                                          │    │       .define("durable-log", StatusAggregatorImpl.ANY)                    │                                                         
       │                                          │    │       .define("storage-writer", StatusAggregatorImpl.UNANIMOUS)           │                                                         
       └──────────────────────────────────────────┘    │       .build();                                                           │                                                         
                                                       │                                                                           │                                                         
                                                       │                                                                           │                                                         
                                                       └───────────────────────────────────────────────────────────────────────────┘   
```

## Design Philosophy
Some of the decisions made have been based in some of the following principles:
* `HealthComponent` objects describe a high level structure (hierarchy) about the make-up of the components used to arrive at a health decision. This structure should ***not*** be dynamic and therefore `HealthComponent` objects should *only* be registered, but not removed.

    It makes little sense (in an abstract way) to define some method used to gauge the health of a system and then be able to maniuplate them at will. If we think of them as requirements for health, we are changing contract we originally imposed. This would then also complicate matters for any outside observers monitoring the health of this system.

    Founded on the above, `HealthComponentConfig` is viewed as a way to define this contract. The `HealthComponent` objects must be defined ahead of time but the individual `HealthInidcator` can (currently) be registered to a `HealtComponent` on the fly. 
    * This partially contradicts my statements above, but is as such due to uncertainty in the best way to register these 'workers'.


## Interfacing with the Health Service

#### **HealthService Startup**
Referencing the `HealthServiceImpl` class initialize a *singleton* `HealthService` that will be used as the interface to initializing the `HealthService`. 
* The `configure` method either configures the service with defaults (if called implicitly) or accepts both a `HealthServiceConfig` (which provides configuration of server related properties) and `HealthComponentConfig` which defines the logical groupings that should exist.
* To complete the initialization (create registry and start HTTP service) the `start` method must be called.

#### **HealthIndicator Creation & Registration**
Once the `HealthService` has started, the client can begin to register `HealthIndicator` objects. The best way to register these is *still unconsideration* but currently one would create a sub-class that `extends HealthIndicator` and implements the `doHealthCheck` function, which performs the 'real' health check functions.
* Currently you must explicitly register via `HealthService.register(...)` but ideally this process would be automatic.
* Another appoach to try instead of using a nested class is to instead refactor the `HealthIndicator` as a functional interface.

Using a contrived example:

```java
import io.pravega.shared.health.impl.HealthServiceImpl;

class Throttler implements ..., ... {

    private final static HealthService HEALTH_SERVICE = HealthServiceImpl.INSTANCE;

    Throttler(...) {
        HEALTH_SERVICE.register(new ThrottlerHealthIndicator("segmentstore-throttler"));
    }

    ...

    class ThorttlerHealthIndicator extends HealthIndicator {
        void doHealthCheck(Health.HealthBuilder builder) throws Exception {
            if (currentDelay.get().remaining.getRemaining().getSeconds() >= ARBITRARY_CUTOFF) {
                build.status(Status.WARNING);
            } else {
                build.status(Status.UP);
            }
            build.alive(true);
            build.ready(true);
        }
    }

}
```

## Rest API

The REST API can be segregated into two parts, ones that target a specific `HealthComponent` and ones that don't.

The `HealthEndpoint` class defines the routes made available:

* `/ping`
* `/health`
* `/health/readiness`
* `/health/liveness`
* `/health/components`
* `/health/details`

With the exception of `/health/components` which returns a list of strings, each `/health/...` route will
return some subset of key-value pairs in the following *JSON* (the serialization of `Health`) blob.
```json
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

The `HealthComponentEndpoint` class defines most of said routes, prefixed with a `id` path parameter, used to specific a particular `HealthComponent` of interest.

## Areas of Consideration

The following areas are places where the exact direction that should be taken is unclear, work has yet to be done, or some particular challenges that have been presnted.

* Registration of `HealthIndicator` objects.
* `HealthComponentConfig` format.
* Improve graceful shutdown/cleanup of resources (`@AutoClosable`).
* Should `HealthIndicator` objects also be defined statically?
* 

## References

1. https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
2. https://mesosphere.github.io/marathon/docs/health-checks.html
3. https://docs.docker.com/engine/reference/builder/#healthcheck
4. https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-features.html#production-ready-health
5. https://github.com/spring-projects/spring-boot (Much inspiration was taken from spring-boot, however most similarities end at the naming convetions.)
