## Client/Server real-time data sync for FRP apps

The following is based on the excellent post by [Tonsky](tonsky.me) [The Web after tomorrow](http://tonsky.me/blog/the-web-after-tomorrow/)

> The second catch is that filters and subscriptions change over time. This is not a performance problem (usually), but more of an organisational one. How do you track subscriptions? How to detect dead ones and how to collect garbage? On a client we can benefit from a insufficiently praised React feature: *component life cycles*." 

> By listening for _didMount_ and _willUnmount_ we can reliably track when components (and their subscriptions) come and go. That way we always know exactly what our visitor is looking at. On a server, though, it’s just timeouts, refcounting, periodic cleaning and careful coding. No rocket science here."

Notes:

- [Turning the database inside out](https://www.youtube.com/watch?v=fU9hR3kiOK0)
- [CRDT](https://www.youtube.com/results?search_query=crdt)
- [Distributed, Eventually Consistent Computations](https://www.youtube.com/watch?v=lsKaNDj4TrE)
- [SyncFree](https://syncfree.lip6.fr/)
- [Unifying Tables and Streams with Kafka and Transaction logs](https://www.youtube.com/watch?v=9RMOc0SwRro)

## Overview and assumptions
The general idea of this architecture, is to base it on transaction logs and materialized views all the way down... We want to leverage the core architecture of DataScript and Datomic, on client and server and the fact that they have the same data and query model.

At the highest level, we see the distributed system as the classical problem of synchronising state between peers, with a master node (server or server cluster) in the middle. However with the obvious limitation, that for large datasets we don't expect to sync all server data to each of the client peers. 

Client databases have limitations and besides don't need to have access to the entire dataset (also for security reasons, data load/bandwidth etc). 

We want partial replication of a master dataset to individual materialized views of the dataset at each client. These materialized client views are dynamic in nature, as the client changes scope of view.

Each such view can be composed of domain models with different sync strategies/characteristics. Some change frequently and require Real time streaming updates, while others are more static in nature and are fine with infrequent batch sync (traditionally via Ajax request/response).

An App might have a chat with Messages streamed in real time, and a Project list updated infrequently. 
Other domain models might fall somewhere in the middle, such as Project Tasks or Repository Commits.

### Access control (filters)
On the server we will assume that each client queries a coarse grained materialised view of 
the DB, which only exposes data that the client has access rights to. The pipeline feeding data to the client (socket stream) can have additional data/security filters for more fine grained control.

As an example, say we have a Repo Manager app like Github. Certain users might not have access to private repos or only access to a limited set of "data views" within a given Project or Repo. Most of this filtering could be done server side

#### Fine grained filters
We could also filter on what data needs to be available for the components currently mounted in the DOM. 

### Transient data
Each component could be linked to one or more specific entities, have query params (such as paging) and other data filters. Such data filters would be transient by nature, but still need to be communicated to the server.
They also need to be part of app state for undo/redo functionality, tracking the full app state, however this transient data should not be synced with the server! 

Transient data could either be handled/stored separately, such as in `local-` or `sessionStorage` or stored as part of the full DataScript app state, but ignored by the server. Transient transactions could simply be marked not to be synced with external nodes.


Transient data in [Cat chat](http://tonsky.me/blog/datascript-chat/)

```cljs
(server/call server/whoami []
  (fn [user]
    (d/transact! conn [(assoc user
                         :user/me    true
                         :user/state :loaded)])))
```

Notice how user object gets augmented. Persistent attributes like :user/name or :room/title come directly from server DB. But some stuff only makes sense on a client: who current user is, which room is selected — session-dependent stuff. We store these transient attributes in the same DataScript database, exactly at the same entities. They will come in handy when queries kick in.

### Sync strategies

Since we have a transaction log, we could push new transactions committed on the server to all clients. 
However in many real world scenarios, we don't want to do this: 

- Clients don't need (or allowed) access to all the data, only a subset
- Each client only needs data relevant to current app view state (ie scope in form of active components)

However in some cases pushing transactions makes good sense, especially if we can filter/transform outgoing transactions given some constraints (only set of Entity types) or alternatively filter on the client given current view scope or other parameters.

Depending on application needs we might want to batch load a large subset of the server DB, then sync deltas from there. Or perhaps only deltas related to active components etc. We might also need to integrate with offline state as well, so the architecture should be designed to be sufficiently flexible with small composable building blocks (functions) to be assembled to fit the scenarios of the app.

The following are some examples of common DataScript/React FRP architectures

[acha-acha](http://tonsky.me/blog/acha-acha/)

Full database 14k facts transferred to client on initial load, then deltas via web sockets

[Cat chat](http://tonsky.me/blog/datascript-chat/) 

server sync + react architecture

[menu playground](https://github.com/tonsky/datascript-menu)

Uses query subscribers to update components reactively on data change

### Peers and master

It turns out that our requirements are very similar to the [Datomic distributed architecture](http://docs.datomic.com/architecture.html). Turtles all the way down...

Here an extract:

Peers read facts from the Storage Service. The facts the Storage Service returns never change, so Peers do extensive caching. 

*Each Peer's cache represents a partial copy of all the facts in the database*. 

*The Peer cache implements a least-recently used policy for discarding data, making it possible to work with databases that won't fit entirely in memory.* 

Once a Peer's working set is cached, there is little or no network traffic for reads.

Peers write new facts by asking the Transactor to add them to the Storage Service. The Transactor processes these requests using ACID transactions, ensuring they succeed or fail atomically and do not interfere with one another. 

*The Transactor notifies all Peers about new facts so that they can add them to their caches.*

### Client GC

How do we efficiently implement "Garbage collection" on the client? 
Can we mimic the *least-recently used* policy for discarding data used by Datomic on the server?

Since we can track the application going through various view states, we can also track which facts are being displayed. We could then keep an index to those facts and track which are the least recently used and can be deleted from the client cache (ie DataScript DB).