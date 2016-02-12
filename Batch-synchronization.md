Batch synchronisation may have other characteristics than delta sync, which we will explore here.

The simplest batch sync is to simply transfer the complete state of the node (server or client) to another node, typically by sending the entire transaction log. This works for client->server, but not always from server->client. 

The client DB may not need or want the entire data set but only a small subset. It may be difficult to partition the data to the needs of the client solely using the transaction log. 

In most cases the client needs either: 

- ranges from specific types of entities (pages of tables)
- subset of the graph (to populate its component tree)

We will explore various approaches to achieve these requirements. Note that batch sync (that is client initiated) is a full roundtrip and so the bach update from the server may need to merge with transactions (or graph snapshot) on the client. More on this to follow...