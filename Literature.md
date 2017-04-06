
Review of literature on Datalog, tuple syncing, CRDTs etc, in relation to Datsync.

Feel free to add a link, and once you've read, provide a contextual abstract/summary as pertains to the Datsync project.

## Eve

From the makers of LightTable. This is an interesting project as they have many overlapping concerns. We should keep ourselves informed.

- [eve.git](https://github.com/witheve/Eve) `[:code]`
- [How Eve unifies your entire programming stack](https://hackernoon.com/how-eve-unifies-your-entire-programming-stack-900ca80c58a7?gi=e5205d415f57) `[:blog]`
  * [Part 3](https://hackernoon.com/throwing-off-our-scope-chains-7567beb2d0b6) Explains that they are getting rid of Lexical Scoping (no nested lets) because it's bad for debugging. They're not sure if this is a good idea in all cases, but they are pretty sure it's good for basic data processing
  * [Part 4](https://hackernoon.com/smalltalk-and-protein-programming-4da245ac93e2) They have an alternative to event programming they call protein programming. Basically all blocks of code are unordered and wait around for certain data conditions before they operate. It's the [blackboard](https://en.wikipedia.org/wiki/Blackboard_system) pattern
- [Flappy Eve](https://github.com/witheve/Eve/blob/master/examples/flappy.eve) `[:code]`
- [With Eve](http://witheve.com/) `[:doc]`
- [Experiments in visual programming](https://github.com/witheve/eve-experiments/blob/master/design/visualProgramming.md) `[:blog]`



## cqrs-server

Doing things similar to Eve, but using onyx, kafka, and datomic.

- [cqrs-server.git](https://github.com/Yuppiechef/cqrs-server) `[:code]`

- [Introduction to cqrs-server](http://yuppiechef.github.io/cqrs-server/) `[:blog]`



## Om (next)

- [server side rendering](https://anmonteiro.com/2016/09/om-next-server-side-rendering/)



## Differential Dataflow

- [differential-dataflow.git](https://github.com/frankmcsherry/differential-dataflow) `[:code]`

- [Differential Datalog](https://github.com/frankmcsherry/blog/blob/master/posts/2016-06-21.md) `[:blog]`
  * Examples are in Datalog

- [Differential dataflow](https://www.microsoft.com/en-us/research/wp-content/uploads/2013/01/differentialdataflow.pdf) `[:research]` [[alt](https://www.microsoft.com/en-us/research/publication/differential-dataflow/)]

- [Introduction to differential dataflow, part 1](https://github.com/frankmcsherry/blog/blob/master/posts/2015-09-29.md) `[:blog]`
  * Examples are in Rust

- [Introduction to differential dataflow, part 2](https://github.com/frankmcsherry/blog/blob/master/posts/2015-11-27.md) `[:blog]`
  * Examples are in Rust



## Magic Sets

- [Magic Sets and Their Application to Data Integration](http://www.wfaber.com/research/papers/icdt2005.pdf) `[:research]`
[[alt](https://link.springer.com/chapter/10.1007/978-3-540-30570-5_21)]

> Dealing with a co-NP-complete problem can appear unfeasible, or even crazy in
a database setting where input may be very large. However, our present results show
that suitable optimization techniques can “localize” the computation and limit the inefficient (co-NP) computation to a very small fragment of the input, obtaining fast queryanswering,
even in a powerful data-integration framework.


- [More Efficient Datalog Queries: Subsumptive Tabling Beats Magic Sets](http://www3.cs.stonybrook.edu/~liu/papers/RuleQueryBeat-SIGMOD11.pdf) `[:research]`



## Propagators

- [Gerry Sussman - We Really Don't Know How to Compute!](https://www.youtube.com/watch?v=O3tVctB_VSU) `[:video]`
- [Lambda Jam 2016 Edward Kmett- Propagators](https://www.youtube.com/watch?v=acZkF6Q2XKs) `[:video]`


## Other


- [CSE 544 Principles of Database Management Systems](https://courses.cs.washington.edu/courses/cse544/16au/lectures/lecture05-datalog.pdf) `[:slides]`
  * Includes the naive and semi-naive approaches to Datalog query resolution
- [The CALM Conjecture: reasoning about consistency](https://databeta.wordpress.com/2010/10/28/the-calm-conjecture-reasoning-about-consistency/) `[:intro :research]`
- [GraphQL](http://graphql.org/) `[:doc]`
- [Data Denormalization is Broken](https://hackernoon.com/data-denormalization-is-broken-7b697352f405) `[:blog]`
  * Proposes that data denormaliation engines (vaporware) need to be made, so that we can write code that is both efficiently run and easy to reason about while coding. Eve guys are thinking this way.
- [Secure Scuttlebutt](http://scuttlebot.io/more/protocols/secure-scuttlebutt.html) `[:doc]`
- [https://github.com/ipfs/research-CRDT](https://github.com/ipfs/research-CRDT)
- [hitchhiker-tree.git](https://github.com/datacrypt-project/hitchhiker-tree) `[:code]`
- [Streamlog](http://web.cs.ucla.edu/~zaniolo/papers/streamlogVienna.pdf) `[:research]`
- [Onyx 0.8.0: Automatic State Management](http://michaeldrogalis.github.io/jekyll/update/2015/11/12/Onyx-0.8.0-Automatic-State-Management.html) `[:blog]`
- [The Environment as A Value](https://groups.google.com/forum/#!topic/clojure-dev/S8BawG7nzJA/discussion) `[:message-thread]`
- [State Space Representation](https://en.m.wikipedia.org/wiki/State-space_representation) `[:wiki]`
- [distributed-systems-and-the-end-of-the-api](https://writings.quilt.org/2014/05/12/distributed-systems-and-the-end-of-the-api/) `[:blog]`
- [Deconstructing CCS and CSP: Asynchronous Communication, Fairness, and Full Abstraction](http://www.cs.cmu.edu/afs/cs/Web/People/brookes/papers/mfps16paper.pdf) `[:research]`
- [Making reliable distributed systems in the presence of sodware errors](http://erlang.org/download/armstrong_thesis_2003.pdf) `[:research]`
  * Principles from erlang design
  * Hahaha. That's hilarious. The paper says "software" in the title but when you copy and paste it says "sodware"

