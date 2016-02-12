Delta synchronisation is a sync variant of small changes that is synced between all (or most) nodes typically via transaction log synchronisation using CRDTs.

We will here explore how this can best be achieved and how to handle automatically resolve merge conflicts.

A transaction log can be seen as a set of adds and removes. In Datomic/Datascript terms, this would be assert and retract. Adds and removes can come in out of order. We can only approximate causality, and thus we need a way to merge these transaction sets in a way that is: idempotent, commutative and associative, that is whatever order you apply the add/remove operations in, you will (eventually) end up with a consistent state.

Modern distributed databases such as Riak, Casandra etc. all use CRDTs to achieve this.
A CRDT is an idempotent, commutative monoid aka a joint Semi Lattice. What does this mean in practice?

- Idempotence: A x A = A
- Commutative: A x B = B x A
- Associative: A x (B x A) = (A x B) x C

Where `x` is an operation.

*OR-Set* is a CRDT. Concurrent adds commute since each one is unique. Concurrent removes commute because any common pairs have the same effect, and any disjoint pairs have independent effects. Concurrent add(e) and remove(f) also commute: if e != f they are independent, and if e = f the remove has no effect. We leave the corresponding state-based specification as an exercise for the reader. 

*2P Set* (Two phase set), Can't add an already deleted element (Tombstone set). Has a tombstone that maintains deleted elements. 

*LWW element set*, adds a (logical) Timestamp to each set. Last one wins.
Graphs can be built from sets.

CRDTs are monotonic data structures, meaning that data is never immediately deleted. Hence CRDTs operate with concepts such as tombstones for resolution. We can use these tombstones to notify clients that their deletes have been discarded (ie. overruled).

The best solution is likely to use some sort of combination of: OR, 2P and LWW sets, possibly with a logical (Lamport) timestamp. Experimentation and gradual improvement is needed here...

The nice thing about the Datalog data model is that everything is an identity, including attributes, so that it is easy to compare if entity operations conflicts, such as adding to or removing an entity which is a tombstone.

The CRDT resolution can be used both on the server and client, however on the client, the server transactions should take precedence, since the server is "the single source of truth".
