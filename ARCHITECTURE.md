# Parallel You Architecture v1.0

> _A simple, opinionated thought organizer_

## 1. Purpose & Philosophy

Parallel You was developed primarily to help myself think. I took this need as an opportunity to share this architectural idea that has been coming together for quite some time. I hope this architecture can be of use to small organizations who want a huge technology and efficiency advantage against much larger competitors. It is also suitable for any other small organization looking to cut costs. And finally, as a template for larger scale deployments. Projects accumulate rapidly, and a dashboard to visualize time and effort helps immensely in planning. The secondary purpose is to demonstrate its architecture and offer examples on how to reuse it in other applications.

### Message-shaped reality

Parallel You functions by exchanging `Messages` between components. Each component is updated of the requests and updates from interesting components. Messages are exchanged over a _Bus_, and an individual component can stay up-to-date with its peer components. Components do not require knowledge of each other, only that their messages conform to the specification, and that it has passed through the bus. More components can be added in a non-disruptive fashion by creating new services and commands and events, and simply attaching them. If there is a service that responds to a command, the bus will find it, and if the client is configured to send it and listen for response events, then the whole system remains agnostic of its individual components.

### Intentional minimalism

This architecture scales immensely. Experience will tell you that scaling an application becomes extremely difficult after a critical mass is reached if the architectural foundation is not solid. Refactoring and adding new features becomes increasingly difficult as developers get overwhelmed with maintenance tasks, and small bugfixes are difficult to make, and must go through a full process to be released.

By reducing the number of components to maintain, the system can be maintained by as few as 1 or 2 people, and rapidly improved. Reduced maintenance requirements and well-structured and readable code allow software to last decades instead of just a few years. In a world with emerging AI, long-lived systems with extensive domain-specific memories and years of machine learning will be one of the biggest payoffs of building systems meant to last, not be recycled.

### Self-assembling interfaces

Redundancy is one of the more common culprits when bugs and incoherence creep in. If each component must maintain its own interface and data contracts, the chance for mismatch and unintentional consequences is high. Therefore, there is a single source of truth for the API - the bus. A simple Python FastAPI application will discover the intended web API by introspecting the RabbitMQ exchange for the application. By finding queue bindings, routing keys can be discovered, and an API built from the routing keys. Additionally, the minimal FastAPI application is much easier and less frequently maintained than a verbose API specification. If the bus is the contract, then the API is always in sync with the domain.

### Commands in, Events out

Clients attach to the web broker with a unique session ID. The web broker is connected to the **commands** queue. Upon receiving a message from a connected client, the web broker will transport the raw JSON to the command queue after verifying the message envelope. The web broker is also connected to the **events** queue, as a consumer. When a command handler processes the command, it will emit _Events_ in response. For example, the command `thread.list` might be sent with any necessary parameters, and the **ThreadService** would process the command, and emit a `threads.listed` event in response. The web broker would then look at the event envelope and push the event back to the connected client via WebSockets.

### No duplicated schemas

Another way to reduce redundancy is to keep a single source of truth for domain and interface contracts. In Parallel You, the single source of truth is the domain model. The messages contained within the domain model will be mapped back to the message bus topics, and then the FastAPI application will introspect the message bus to infer the web API.

### System-as-nervous-system

The system can be visualized as a nervous system. Key nodes (microservice entrypoints, client web broker) have trees of nodes behind them, and small packets pass between nodes to exchange information and commands. The human nervous system functions in very much the same way - a nervous impulse (tiny molecules) travels from the central nervous system (service endpoint) to the appropriate organ (microservice), which will emit hormones (events) or additional impulses (fan-out) as a result. The human nervous system works because small, simple signals move between loosely coupled structures. Parallel You mirrors this: tiny messages flow between independent services, and the system coordinates itself.

## 2. System Topology

The entire stack is presented here, and the rationale for the specific technology chosen presented. It may well be that there are use cases in which other technologies are more appropriate to the problem at hand, which is why the system has been designed to be easily extended in both the Repo and Bus components.

### API Layer (FastAPI)

FastAPI is a very simple approach to Web APIs. Python is plenty capable of supporting a thin proxy to a message queue and dispatching events. And, of course, it can do any other Pythonic things. However, the idea is that the API should not do any heavy lifting, merely orchestration and brokering. The FastAPI application provided introspects the current state of the application's Bus exchange to infer the required Web API - it will always be in sync with the backend.

### Domain Services (C# v9 microservices)

Experimentation with Python led me to conclude that its async model struggled under sustained high-concurrency RabbitMQ workloads. C#'s true async runtime fit the continuous message-consumption pattern better.

### Repository Layer (Mongo or Memory)

During early development, the in-memory repository was very useful for rapid iteration. Of course, the point of Parallel You is persistence, so I decided that a document database most closely matched the data structures I was intending to persist. Indeed, these documents were already in JSON after being serialized to the bus, so persisting JSON to MongoDB was a natural conclusion. Again, not the only one, but a very good choice.

### UI Layer (Blazor WASM)

A surprising dark-horse tech from Microsoft, but Blazor is really the only framework that realistically allows for true async in a browser sandbox. It still has to pipeline WASM primitives to a single-threaded backend, but at least the browser will give you async. React and similar frameworks fight the browser's single-threaded model; Blazor aligns with it.

### Event Stream (WebSocket-based session pumps)

We are obviously not going to connect directly from the UI layer to the message queue, so there needs to be a mechanism by which the web broker can emit events back to the client. WebSockets is perfect for this. It can also be secured with SSL later.

## 3. Envelope Protocol

### Envelope shape

### Meta block

### Body block

### Session targeting

### Correlation IDs

### Reply channels

## 4. Command/Event Model

### Message → Command → Event hierarchy

### Routing keys

### Semantic responsibilities

### Idempotence expectations

### Serialization strategy

## 5. Dynamic API Generation

### No controllers?

### No explicit endpoints?

### RabbitMQ API introspection drives # Black Circuit Design, Inc.
**Architectural consulting, systems design, and applied engineering**

I’m **Brian Richardson**, operating under **Black Circuit Design, Inc.** — a small, highly technical consultancy focused on clear, scalable architecture and well-designed systems.

---

## What I do

**Enterprise & Solution Architecture**  
End-to-end system design, modernization, and architecture documents that developers can actually follow.

**Infrastructure Engineering**  
Kubernetes, Linux, automation, security patterns, cloud integration, and building environments that small teams can maintain.

**Software & Systems Modelling**  
Domain-driven design, event/message-driven architecture, and high-coherence modular systems.

**Technical Writing & Concept Design**  
Clear, structured documentation, architectural roadmaps, and narrative/technical integration when needed.

---

## Current Work

Most of my active engineering lives in:

- **Aetheric Forge** – private infrastructure stack (automation, K8s, self-hosted services)  
- **Parallel You** – architecture-driven personal OS / productivity platform  
- **Baator World** – simulation engine + technical storytelling framework

While these are personal projects, they demonstrate the technical approach Black Circuit brings into commercial work:  
**clarity, reproducibility, reduced complexity, and systems that scale without chaos.**

---

## How I work

- Languages & tools: `Python · Kubernetes · Linux · Ansible · Docker · Git · YAML`  
- Design principles: clear boundaries, intentional abstractions, message-focused communication, small-team maintainability  
- Values: honesty, precision, low-drama engineering

---

## Contact

If your organization needs architecture, infrastructure guidance, or bespoke systems design:  
📧 **brian@aethericforge.ca**

Org GitHub (Black Circuit): *coming soon*
route creation

### Path construction via routing keys

### JSON Passthrough

### Contract consolidation

## 6. The Service Pattern

### Command handlers discovered by reflection

### Self-registration via RoutingKey

### Dispatch model

### Worker minimalism

### Event publication

## 7. Repository Abstraction

### Still Repos?

### But simple Repos

### Persistence doesn't modify domain design

### Identical public contracts

## 8. UI Event Loop

### Session-based consumer binding

### Session-scoped event delivery

### Live-updating UI via WebSockets

### No polling

### Projection logic in UI only

### Backend never needs UI awareness

## 9. Operational Notes

### Scaling horizontally

### Compensating behaviors

### Contention & concurrency

### Observability (events > logs)

### Error shaping

### Retry behavior

## 10. Extending the System

### Adding a command type

### Adding a handler

### Adding event emission

### API and UI auto-update

### The system _breathes_ around new capabilities

## 11. Security

### RabbitMQ policies

### Session event scoping

### Envelope sanitization

### Event-only data leaving domain services

### Zero trust between layers except message contracts

## 12. Credit & Licensing

### AGL Principles

### Required attribution

### Influence notes

### Canonical patterns

### How to reuse responsibly
