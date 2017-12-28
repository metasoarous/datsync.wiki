Batch synchronisation may have other characteristics than delta sync, which we will explore here.

The simplest batch sync is to simply transfer the complete state of the node (server or client) to another node, typically by sending the entire transaction log. This works for client->server, but not always from server->client. 

The client DB may not need or want the entire data set but only a small subset. It may be difficult to partition the data to the needs of the client solely using the transaction log. 

In most cases the client needs either: 

- ranges from specific types of entities (pages of tables)
- subset of the graph (to populate its component tree)

We will explore various approaches to achieve these requirements. Note that batch sync (that is client initiated) is a full roundtrip and so the bach update from the server may need to merge with transactions (or graph snapshot) on the client. More on this to follow...

A batch sync is initiated by the client in order to get the full state needed for a scope view. This is needed on initial rendering of main data pages and on each top level view/scope change. Delta sync can then work on more granular view changes or when the view is static.

Batch sync has the objective try to get all relevant facts since the last time the client was connected to the server. For this reason we can use the "time machine" features of Datomic, and simply transfer facts since the last time the client was synched. This timestamp can be saved on the client in `localStorage` f.ex. 

For a database that has millions of facts (perhaps having transaction data for several months or years) it is not generally practical or feasible to replicate the full DB to the server. We can't simply do a snapshot since a given time, since even the first transaction may still be relevant (not retracted). In theory we could compact the transaction log, to only keep the latest assertion of each entity, but the log might still be way too large to replicate in full.

In the Datascript sample app [acha-acha](http://tonsky.me/blog/acha-acha/), the complete transaction history of of ~14k facts are copied to each client in ~150ms. We could use this simple approach (with optional security policy?) for up to 20k facts, then switch to alternative batch strategy beyond that. 

We could alternatively batch transfer per entity model, such as filtering/copying: all Projects, all Todos etc.

Doing this batch sync via a WebWorker would result in a much better user experience (no GUI thread interference!)

We could even combine this with Server page rendering, using an efficient async progressive rendering for "first render" using something like [Marko](http://www.ebaytechblog.com/2014/12/08/async-fragments-rediscovering-progressive-html-rendering-with-marko/) (by E-bay)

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

From this [tutorial](http://docs.datomic.com/tutorial.html) we know that we can add a full map (merged tree) to the DB, which will then be executed as a set of add operations.

... Each map a transaction contains is equivalent to a set of one or more add operations. The map must include a :db/id key identifying the entity data is being added to. It may include any number of attribute, value pairs.

```cljs
{ :db/id entity-id
  attribute value
  attribute value
  ... }
```

Internally, the map structure gets transformed to the list structure. Each attribute, value pair becomes a `:db/add` list using the entity-id value associated with the `:db/id` key.

The map structure is supported as a convenience when adding data. As a further convenience, the attribute keys in the map may be either keywords or strings.