
Review of literature on Datalog, tuple syncing, CRDTs etc, in relation to Datsync.

Feel free to add a link, and once you've read, provide a contextual abstract/summary as pertains to the Datsync project.

## Table of Contents
- [Similar Projects](#similar-projects)
- [High Level Concepts](#high-level-concepts)
- [Research Papers](#research-papers)



## Similar Projects

### Eve

[eve.git](https://github.com/witheve/Eve)

#### [How Eve unifies your entire programming stack](https://hackernoon.com/how-eve-unifies-your-entire-programming-stack-900ca80c58a7?gi=e5205d415f57)

In-between implementation details and high level vision

#### [With Eve](http://witheve.com/)  

High level vision.



### cqrs-server

[cqrs-server.git](https://github.com/Yuppiechef/cqrs-server)

#### [Introduction to cqrs-server](http://yuppiechef.github.io/cqrs-server/)

Doing things similar to Eve, but using onyx, kafka, and datomic.


## High Level Concepts

### [Data Denormalization is Broken](https://hackernoon.com/data-denormalization-is-broken-7b697352f405)

- Proposes that data denormaliation engines (vaporware) need to be made, so that we can write code that is both efficiently run and easy to reason about while coding. Eve guys are thinking this way.


## Research Papers

### Differential Datalog

https://github.com/frankmcsherry/blog/blob/master/posts/2016-06-21.md


### Differential dataflow (blog)

https://github.com/frankmcsherry/differential-dataflow


### Magic Sets and Their Application to Data Integration

[Magic Sets and Their Application to Data Integration](http://www.wfaber.com/research/papers/icdt2005.pdf)
[[alt\]](https://link.springer.com/chapter/10.1007/978-3-540-30570-5_21)

> Dealing with a co-NP-complete problem can appear unfeasible, or even crazy in
a database setting where input may be very large. However, our present results show
that suitable optimization techniques can “localize” the computation and limit the inef-
ficient (co-NP) computation to a very small fragment of the input, obtaining fast queryanswering,
even in a powerful data-integration framework.


### More Efficient Datalog Queries: Subsumptive Tabling Beats Magic Sets

http://www3.cs.stonybrook.edu/~liu/papers/RuleQueryBeat-SIGMOD11.pdf



