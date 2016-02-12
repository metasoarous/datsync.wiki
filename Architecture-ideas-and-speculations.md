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

*OR-Set* is a CRDT. Concurrent adds commute since each one is unique. Concurrent removes commute because any common pairs have the same effect, and any disjoint pairs have independent effects. Concurrent add(e) and remove(f) also commute: if e != f they are independent, and if e = f the remove has no effect. We leave the corresponding state-based specification as an exercise for the reader. 

*2P Set* (Two phase set), Can't add an already deleted element (Tombstone set). Has a tombstone that maintains deleted elements. 

LWW element set, adds a (logical) Timestamp to each set. Last one wins.
Graphs can be built from sets.

CRDTs are monotonic data structures, meaning that data is never immediately deleted. Hence CRDTs operate with concepts such as tombstones for resolution. We can use these tombstones to notify clients that their deletes have been discarded (ie. overruled).

A CRDT is an idempotent, commutative monoid aka a joint Semi Lattice. What does this mean in practice?

- Idempotence: A x A = A
- Commutative: A x B = B x A
- Associative: A x (B x A) = (A x B) x C

Where `x` is an operation.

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

### Component queries
We need to send declarative Component Query Params (CQP) for each component currently mounted in the UI. These Query params must encapsulate the component type and data sufficient to understand what data to query in order to feed the component correctly in its current state.

A Query Template can be registered and fetched by component type and then filled in with this data in order to dynamically generate the appropriate query. The template can be a function or generated from a special template language (compiled to a template function)

The infrastructure for component queries could likely be reused on client and server.

```cljs
;; memoize/cache query 
;; only update if params change! 
;; perhaps using params subscriber!
(defn query-template [component params]
    ;; fetch template by component type from params
    (let [
      type (:type component)
      template (get-template type)
      query (build-query template params)]
    )
    
(defn build-query [template params]
    ;; a template consist of a builder and a blueprint
    (let [:keys [builder blueprint] template]
        ;; builder could use use spectre to insert query params into query blueprint
         (builder blueprint params)))
    )
```

### Managing client component subscriptions

We need to leverage the React lifecycle method such as `componentDidMount` and `componentWillUnmount` (or equivalent Clojure DSL mechanism) to register/unregister the component from auto-sync.

For each active/mounted component we need to send the following info type of Components (such as TodoItem and unique identifier of Component (such as: `:user @kmandrup, :list 1`)

This should give both client and server enough knowledge to figure out exactly how to fetch/query the data needed for that component instance

Note: Some of this infrastructure is apparently now supported by Posh?

```
(defn queryParams
  [...]
    (let [
      ;; query params: page, itemsPerPage
      page (:page subscribe [:todo-list id])]
      {:page page, itemsPerPage: itemsPerPage})))

;; memoize??
(defn componentStats []
    {
      :type componentType
      :queryParams queryParams
    }))

(defn componentDidMount
  []
    (notify-mount componentStats))

(defn componentWillUnmount
  []
    (notify-unmount componentStats)

;; only notify of component update if different instanceData
(defn componentWillUpdate
  []
    (= if (diff instanceData))
      (notify-update componentStats)
```

## Cleaning up server subscriptions:
Can be achieved by communicating component Query data needs from client
If server doesn't receive any message from client within some timeout window, 
such as 60 secs, we could/should (perhaps?) clean up subscriber state for that client.

It is interesting whether the server should keep a cache of most relevant component (materialized) views to use for most clients, to be updated periodically or on specific transaction triggers so that each incoming request won't have to require a new server query which would quickly downgrade performance for large scale environments.

Each mount/unmount or change must publish on a channel which are merged, as
these typically happen in a cascade (tree structure of components). 
The server must then keep track of which clients have which components currently mounted and how to (roughly) filter the data to fit their needs, in order not to send way more data than is required for that page!

Fine grained control can also be achieved by sending transient state in the form of query params (meta data), such as paging index etc.

For components that have multiple instances on the page, each must have a unique id, for 
which we can maintain such transient data.

The function `send-ui-graph` will send the current full UI graph, of component types with ids for server to figure out how to best serve data for those needs...

```cljs
## Client
Listens to new Component mounts/unmounts and query param updates. Requests new component-graph state each time a change is triggered.

```cljs
;; rename to component graph
(defn assemble-component-graph []
  ;; listen to mount
  ;; listen to unmount
  ;; merge into component-graph
  (send-ui-graph-to-server component-graph)  
  )
```

Alternatively we only send the difference from last component-graph state, to save on communication overhead (ie. bandwidth).

```cljs
(defn send-component-graph-to-server [component-graph]
  ;; send graph data on socket
  )

;; do we really need to use a full component graph with data?
;; maybe it makes sense for the first request, "new page" or after we have been offline?
(defn receive-component-graph-from-server(component-graph)  
```

```cljs
;; server
(defn receive-ui-graph-from-client [socket-id component-graph]
  ;; split into component parts and async handle each via query 
  (let [populated-component-graph (populate-graph component-graph)]
      ;; send updated ui/state graph back to client!!
      ;; is it bester to send entire graph or sub-graphs?
      (send-component-graph-to-client socket-id populated-component-graph)
  )

  ;; perform queries async (perhaps first assemble queries?)
  ;; insert query results in ui/state graph 
 (defn populate-graph [component-graph]
   ;; ... divide and conquer! async map/reduce
   ;; https://clojuredocs.org/clojure.core.async/reduce
   ;; or maybe: https://gist.github.com/daveray/8662410 ??
     (->>
         (map (fn [component]
                (async/thread 
                   (do-component-query component)))) ; creates a thread per call
         (async/merge)                   ; merges the channels returned into 1
         (async/reduce merge {})         ; reduces items in chan with merge
         (async/<!!))
   )

(defn do-component-query [component]
  ;; find via Registry (see below)
  (let [query (find-query-handler component)]
    (query component))
```

Now we need a "clever way" to re-assemble state retrieved for each component, 
using some convention. Similar to Om.next, GraphQL etc. 

The best approach might be to use 3-way merge of node graphs.
When we send the component-state query to the server, we send a logical time stamp (transaction version id). When we receive node graph data back, we can compare current client component state with server state and base state (from before we issued query, async snapshot cache entry). From these 3 graphs we can do a 3-way merge to set the client state, merging changes on both server (master) and client (local).

Note that this query approach should not be used as the main sync approach in most cases. It is likely most appropriate when doing top level scope change, such as top menu in app or going switch between user/admin mode etc. or when the app is bootstrapped. In any case, the client might already have data even on app bootstrap (such as preloaded from IndexDB store) in which case we need a merge (scope overlap).

### 3-way merge of graph structures

We can perform a 3-way merge efficiently `O(n log(n))`

For most real life scenarios, we expect 2-4 levels of nesting with no more than 10-50 data items for each merge, so it should be super fast! Most of the UI is static structure and styling, with only a few data items :)

```
Note: On any merge conflict, ask client to resolve (5 secs). Server changes wins on timeout or declined resolve.

Example: no conflicts
-----------------------------------
Base:   [A [B [x y] C]]
Server: [A [Z [d y] C]]
Client: [A [B [x a] C]]

Compare A, A, A: A : [A]
Compare B, Z, B -> Z : [A [Z [x y]] ;; will overwrite change B.a from client
Compare C, C, C -> d : [A [Z [d] a] C]

Result: [A [Z [d] a] C]
---

Example: Mixed changes (conflicts)
-----------------------------------
Base:   [A [B [x y] C]]
Server: [A [Z [-x y] C]]
Client: [A [-B D]]

Compare A, A, A: A : [A]
Compare B, Z, -B  -> Z  : [A [Z]] *1*
Compare x, -x     -> -x : [A [Z []]]
Compare y, y      -> a  : [A [Z [y]]]
Compare y, y      -> a  : [A [Z [y]]]
Compare C, C, D   -> D  : [A [Z [y]] D]

*1* : App may request user to resolve conflict: delete (own) or update (server)?) 
Server/add wins by default if not resolved by user.  

Result: [A [Z [y]] D]
```

On the server we need a registry of queries per component type. Possibly we can reuse 
queries from client (as per posh). Requires that queries are maintained in a separate 
namespace in one file (conventions!)

```cljs
(register-component-queries {
  :TodoList todoListQuery ;; username, id, page, itemsPerPage
  :TodoItem todoQuery ;; label, status
})
```

## Transaction log synchronization

```cljs
;; filters transaction log, multiple filters can be composed
;; filter-log(log: SyncLog) -> SyncLog

{transact: log, commit: log, cancel: log}
```

Each log is a simple list of `SyncLog`
Each socket groups together transactions by `socket-id` key `{user-123: [log]}`
send back sync response to client: `{socket-id: id, commit-log: log, cancel-log: log}`

First filters log. Then asynchronously:
- send transations to Datomic that are approved to be committed
- notifying clients of non-committed transactions (for info or intervention/playback)

Note that the filters can be composed from a mix of standard and custom strategies, such as LWW (Last Write Wins) etc. Compare Entity/Attribute conflicts by looking at each transaction in the log.

Note also that we need similar merge stategies on the client, since a client can be offline for a while (between tube stations!) and concurrently update own transaction history to be merged with incoming updates from server!

```cljs
(defn handle-transactions [transact-log]
  ;; `filter` is a composed filter function using `filter-log` internally
  ;; (ie. a pipeline)

  ;; `filtered` is a SyncLog (see above)

  (let [filtered (filter log)]
    (go
      (do-commit (:commit filtered)) ;; async
      (do-cancel (:cancel filtered)) ;; async
    )))

;; group transactions by `socket-id`
;; send each cancelled log subset to socket for that client
(defn do-cancel [log])
  (->
    (group-by :socket-id log)
    (send-cancelled-to-client))

;; commit each transaction to transaction log
(defn do-commit [log-item & rest])
    (commit-transaction log-item)
    (recur rest))

;; receives a list of cancelled transactions grouped by socket-id
;; should async send each such group to socket
(defn send-cancelled-to-client [client-log]
  ;; ... use core.async to split and handle each list item
  )
```