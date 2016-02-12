## Client/Server real-time data sync for FRP apps

The following is based on the excellent post by Tonsky [the web after tomorrow](http://tonsky.me/blog/the-web-after-tomorrow/)

> The second catch is that filters and subscriptions change over time. This is not a performance problem (usually), but more of an organisational one. How do you track subscriptions? How to detect dead ones and how to collect garbage? On a client we can benefit from a insufficiently praised React feature: *component lifecycles*." 

> By listening for _didMount_ and _willUnmount_ we can reliably track when components (and their subscriptions) come and go. That way we always know exactly what our visitor is looking at. On a server, though, it’s just timeouts, refcounting, periodic cleaning and careful coding. No rocket science here."

Notes:

- [Turning the database inside out](https://www.youtube.com/watch?v=fU9hR3kiOK0)
- [CRDT](https://www.youtube.com/results?search_query=crdt)
- [Distributed, Eventually Consistent Computations](https://www.youtube.com/watch?v=lsKaNDj4TrE)
- [SyncFree](https://syncfree.lip6.fr/)
- [Unifying Tables and Streams with Kafka and Transaction logs](https://www.youtube.com/watch?v=9RMOc0SwRro)

## Overview and assumptions
The general idea of this architecture, is to base it on transaction logs and materialized views all the way down... We want to leverage the core architecture of DataScript and Datomic, on client and server and the fact that they have the same data and query model.

At the highest level, we see the distributed system as the classical problem of synchronising state between peers, with a master node (server or server cluster) in the middle. However with the obvious limitation, that for large datasets we don't expect to sync all server data to each of the client peers. Client databases have limitations and besides don't need to have access to the entire dataset (also for security reasons, data load/bandwidth etc). So we want partial replication of a master dataset to individual materialized views of the dataset at each client. Note that these materialized client views are dynamic in nature, as the client changes scope of view.

### Access control (filters)
On the server we will assume that each client queries a coarse grained materialised view of 
the DB, which only exposes data that the client has access rights to. The pipeline feeding data to the client (socket stream) can have additional data/security filters for more fine grained control.

##### Fine grained filters
The next level of filters would be what data needs to be available for the components currently mounted in the DOM. This  

### ReversibleQL
Tonsky mentions the need for a Reversible QL. It should be able to query for data on the server and push changes to the client like changesets in Meteor.js or RethinkDB.

Since we have a transaction log, we could push new transactions committed on the server to all clients. 
However in most real world scenarios, we don't want to do this: 

- Client doesn't need to have access to all the data, only a relevant subset
- Security/Access control - what the user should be allowed to see
- Only push data relevant to current view (ie active components)

However in some cases pushing transactions makes good sense, especially if we can filter/transform outgoing transactions given some constraints (such as specific Entity model or remove password of user etc.) or alternatively filter on the client given current view scope or other parameters.

Depending on application needs we might want to batch load the full DB, then sync deltas, or only part of the DB and smaller deltas or only deltas related to active components or screen etc. We might also need to integrate with offline state (or not), so our architecture must be flexible and composable and not constraining/limiting.

The following are some examples of common DataScript/React FRP architectures

[acha-acha](http://tonsky.me/blog/acha-acha/)

Full database 14k facts transferred to client on initial load, then deltas via web sockets

[Cat chat](http://tonsky.me/blog/datascript-chat/) 

server sync + react architecture

[menu playground](https://github.com/tonsky/datascript-menu)

Uses query subscribers to update components reactively on data change

