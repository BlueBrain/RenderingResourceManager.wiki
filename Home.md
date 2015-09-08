# Introduction

It is important for high-performance visualization solutions to take advantage of hardware accelerated scalable parallel rendering. In particular due to the inherent flexible and deployable nature of cluster systems, a large amount of high-performance computing is based on this systems approach, instead of depending on integrated high-end graphics systems. However, the current technology poses a series of challenges:

* systems lack in flexibility in multi-use cluster systems
* the approach acts as a transparent but not scalable abstraction of the graphics layer
* they provide only a special domain solution

To date, generic, easily deployable and scalable parallel rendering frameworks that can be adopted to a wide range of experimental and computational science applications in bio-medical imaging, geo-visualization, computational chemistry, or numerical mathematics are not widely available.

To that end, this project aims to significantly advance the system design and implementation of flexible, distributed and cluster-parallel rendering frameworks.

## Goals

* Develop web-service infrastructure to build cloud-based parallel rendering applications with support for fault tolerance and multi-user load-balancing.
* Make sure that this new infrastructure can be easily deployed by anyone interested in setting up their own Visualization Web Service.

# Use Cases

Bob is a scientist working for the BBP. He has run a simulation after tweaking some parameters, and now wants to visualize some neuronal connections. Bob sometimes uses Java, but he feels much more comfortable using Python or Ruby. Sometimes Bob feels adventurous and uses wget or curl to access web services (wire power!!).

The following basic use cases assume that the 3d models are already loaded into the Data Source, and that Bob know the URL pointing to those models.

## Generate JPEG synchronously, the cumbersome way

1. Bob uses the IG (Image Generator) API to generate a raw image from the 3d data he previously stored in the DS. For this Bob provides the URL of the 3d data to the IG web service. The IS returns a 302 with the URL of the raw image generated
2. Bob uses the encoder API to generate a JPG from the raw data he just created. For that Bob must provide the URL of the raw image he wants to convert. As a result, the API returns yet another URL with the final image in its final state.

### Concerns

With this approach there would be huge amounts of data being moved back and forth, this would obviously not be a good solution.

## Generate JPEG synchronously, the nice way
Bob uses a higher level rendering API.

1. Bob uses a render API (POST method with 3d model + desired parameters) to define his needs and receives a URL pointing to the JPEG generated from his 3d data and rendering configuration.

Under the hood the service will spawn a new rendering cluster and will perform both image generation and rendering in it.

## Requirements

### Functional
* Synchronous/Asynchronous image rendering
* Asynchronous video rendering
* Interactive rendering

### Non-functional requirements

* Infrastructure must be easily deployable
* Efficient use of underlying limited/shared rendering resources

### In details

This section is not to be included in the final Architecture document.

* Store 3d data (CRUD interface, Create Retrieve Update Delete)
* Generate raw image from different formats (Requires specialized hardware)
* Encode raw image data in different formats (Requires specialized hardware)
* Manage (booking/schedule/recruitment/release) available rendering resources. This management operates a two levels
*   Logical Renderer, which may be a single node o a distributed application
*   Individual rendering resources, i.e. nodes in a cluster.

On top of this systems need the following basic libraries and facilities:

* Monitoring library so that services can emit very basic metrics, like counters and timers. Once a service is up we need to be able to monitor its status
* Setup minimum monitoring infrastructure (Statsd, graphite, RDDTools)
* Define authentication/authorization mechanisms
* We need a minimum throttling implementation, to make sure that super greedy customers do not take the service down (also load balancing the front ends to protect from other attacks).

All these basic building blocks will be used to build more advanced applications that our customers will use to visualize all sorts of data generated during the execution of simulations. From this perspective our main customers are:

* Scientists who want to render images or execute some kind of interactive visualization
* Individuals or institutions that have a rendering cluster, and want to offer it as a service

# Architecture

In this architecture there are two public APIs offering basic rendering and data storage services. These public APIs are meant to be used by "external" customers, to render or build more advanced applications on top of them. Internally there are APIs for the Rendering Resources Management (RRM), and the Rendering Resources (RR).

[Blue Brain Visualization (BBPVIZ) > Software Architecture > 2014.R4 - CF.001.jpg]

Figure 1: Rendering web services architecture

The reason to have two different APIs, rather than also exposing the data storage through the rendering front-end, is that the 3d Data Storage Service (DS) may be used for purposes other than rendering, and using the Rendering Front-end (RF) API would not be very intuitive. Besides, it gives as the flexibility to deploy DS independently of the RF.

The RRM is just a wrapper around the ability to create "Renderers on the fly". It also must keep track of the actual "physical" resources available, in order to be able to setup clusters on the fly. The kind of renderers that may be assembled by the RRM is generic. We will provide an implementation able to setup Equalizer applications, as well as simple rendering nodes.
## Sessions

Considering the time that it takes to load a model or a circuit, what we want is the end-user to stick to the same rendering resource. In other words, it is difficult to imagine a stateless system that would be capable of providing acceptable response times. In order to solve this problem, the concept of session has to be introduced. The idea is that the end-client needs to perform the following steps:

* Open a session for a given model/circuit.
* Set camera and scene parameters
* Perform rendering
* Close session

The session mechanism can also be used to free the resources allocated by the end-client, in case the session is closed, but also if the end-client crashed or looses network connection.

A possible implementation of the session mechanism is to allow the Rendering Resource Manager to manage session IDs. The Rendering Resource Manager shall provide the following features:

* Open a session for the end-client, according to the Rendering Resources availabilities. If no resource is available, the session is simply refused. The Rendering Resource Manager must, at any time, have a consistent view of the Rendering Resources and must redirect the end-client to the most appropriate Rendering Resource.
* Check that the session is still being used by the end-client. If the end-client crashed or remains inactive for a given time, the session should be closed in order to optimize rendering resources.
* Close the session and free associated resources.

The Rendering Resource Manager being a single point of failure, it must be replicated. Maintaining a constant view of the system requires a shared storage (SQLite can be a candidate).

## Rendering Front-end

This is a secured API offering basic image generation and rendering services. Ideally this API would be fronted by a Load Balancer (using a virtual IP), but that is in any case something to be decided as part of the deployment model of each individual implementation.

## Web Client application

The Web Client application uses the REST API in order to allocate a rendering resource from the cluster. Once the rendering resource is allocated, the web client application defines scene parameters, camera position and so on. The rendering resource asynchronously returns the generated image/video through the same canal, using for example the existing zmqstream utility class. Regarding video streaming, an interesting video conferencing example already exists on the ZeroMQ website.

## Rendering Resource Manager

The Rendering Resource Manager is in charge of:

* Keeping track of available Rendering Resources and their current state.
* Accepting asynchronous work requests (image generation or encoding), and schedule them according to an algorithm.
* Booking rendering resources for synchronous requests (typically for streaming videos)
* Deciding whether to create or remove rendering resources based on workload.
* Implementing some kind of stickiness based on the model loaded on a particular Renderer. This means that if two request for rendering based on the same model are received, they should both be sent to the same Renderer (the rationale behind this, is that it is very expensive to move the model around, because models contain big amounts of data).
* Rejecting connections when no resource is available

**Security:** This API is not secure, as in it will not use SSL, but it can still benefit from some identity notion in order to only accept requests from the Front-ends, or a particular set of white listed users.

This module links the web-services to the actual rendering resources available in the cluster. Currently Equalizer uses zeroconfig to discover hosts in the cluster. This service will support some "pluggable" discovery mechanism. We will start having a zeroconfig based, and then we will see if we can offer something based on a registry (like zookeeper).

[Blue Brain Visualization (BBPVIZ) > Software Architecture > Rendering Manager - Rendering Resources.png]

Figure 2: Rendering Manager - Rendering Resources

The Rendering Resource Manager needs to keep a consistent view of the world. If this service runs on a single machine, then there is no much problem, we can keep it in memory, and make sure we serialize it every now and then. If the system is deployed as a distributed fashion, then we will need to put in place some mechanism to either share memory (memcached), or use a centralized repository (zookeeper).

This server will receive requests to build "types" of rendering resources, and it will have configuration telling it what physical resources are needed to build such types. It may also accept build requests with specify resource descriptions.

The handling a request has two parts, one "sequential" part in which the "resources" state table is completely locked, so that we can determine whether we have enough resources and block them. Then, in parallel, we proceed to recruit the necessary resources (but they will be already marked as "assigned" in the state table).

## Rendering Resource

A rendering resource is the minimum entity able to be part of a rendering application. We can think of a rendering resource as a node in the cluster. Things that a rendering resource should enable the system to do are:

* Establish a direct connection with the client
* Open/close sessions
* Process scene parameters provided by client application
* Render 3d models held in the filesystem
* Render 3d models held in a location accessible via URL
* Advertise themselves in the network and maintain constant communication with the Rendering Resource Manager, and the client application (Lease mechanism)
* Report status

Considering the current developments carried out with ZeroMQ, communications between the rendering resource and the client using this middleware should be considered.

The lease mechanism is here to insure that the resource is not unnecessarily used in case the client crashes or ceases any activity for a long time. The lease mechanism is usually a keep-alive signal run by the client application are regular times. If the server stops receiving keep-alive requests for a configurable amount of time, the client is considered as gone, the session is closed and the resources are released. The client will then have to restart the process from the beginning in order to access the rendering resource again.
