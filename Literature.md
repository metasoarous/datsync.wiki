
Review of literature on Datalog, tuple syncing, CRDTs etc, in relation to Datsync.

Feel free to add a link, and once you've read, provide a contextual abstract/summary as pertains to the Datsync project.

# Ideas

[Queries as Parsers](https://github.com/metasoarous/datsync/wiki/Queries-as-Parsers)
[Relative Keywords](Relative-Keywords)


## Eve

From the makers of LightTable. This is an interesting project as they have many overlapping concerns. We should keep ourselves informed.

- [eve.git](https://github.com/witheve/Eve) `[:code]`
- [How Eve unifies your entire programming stack](https://hackernoon.com/how-eve-unifies-your-entire-programming-stack-900ca80c58a7?gi=e5205d415f57) `[:blog]`
  * [Part 3](https://hackernoon.com/throwing-off-our-scope-chains-7567beb2d0b6) Explains that they are getting rid of Lexical Scoping (no nested lets) because it's bad for debugging. They're not sure if this is a good idea in all cases, but they are pretty sure it's good for basic data processing
  * [Part 4](https://hackernoon.com/smalltalk-and-protein-programming-4da245ac93e2) They have an alternative to event programming they call protein programming. Basically all blocks of code are unordered and wait around for certain data conditions before they operate. It's the [blackboard](https://en.wikipedia.org/wiki/Blackboard_system) pattern
- [Flappy Eve](https://github.com/witheve/Eve/blob/master/examples/flappy.eve) `[:code]`
- [With Eve](http://witheve.com/) `[:doc]`
- [Experiments in visual programming](https://github.com/witheve/eve-experiments/blob/master/design/visualProgramming.md) `[:blog]`

Eve consists of a runtime that efficiently compiles the queries to a language build around `Changes`:

### Changes

~~~typescript
//------------------------------------------------------------------------
// Changes
//------------------------------------------------------------------------

// Because Eve's runtime is incremental from the ground up, the primary unit of
// information in the runtime is a Change. The content of a change is in the
// form of "triples," a tuple of entity, attribute, and value (or in the RDF
// world, subject, object, predicate). For example, if we wanted to talk about
// my age, we might have a triple of ("chris", "age", 30). Beyond the content
// of the change, we also want to know who created this change and what
// transaction it came from. This gives us enough information to work out the
// provenance of this information, which is very useful for debugging as well
// as doing clever things around verification and trust. The final two pieces
// of information in a change are the round and count, which are used to help
// us maintain our program incrementally. Because Eve runs all blocks to
// fixedpoint, a single change may cause multiple "rounds" of evaluation which
// introduce more changes. By tracking what round these changes happened in, we
// can do some clever reconciling to handle removal inside recursive rules
// efficiently, which we'll go into more depth later. Count tells us how many
// of these triples we are adding or, if the number is negative, removing from
// the system.
~~~


https://github.com/witheve/Eve/blob/master/src/runtime/runtime.ts#L431

### Joins
~~~typescript
//------------------------------------------------------------------------
// Joins
//------------------------------------------------------------------------

// Buckle up, we're going for a ride.
//
// Now that we have a change representation, we need to actually do something
// with it. Eve is a relational language, which means the primary action in
// the language is to join tuples together. Unlike in most relational databases
// where we might do joins by looking at full relations pair-wise and joining
// them together, we need to operate on changes and we want to sidestep the
// cost of figuring out a good query plan for the pair-wise joins. Both of
// these properties require us to look at joins very differently than we
// normally would in say Postgres. Instead, we're going to use a magical join
// algorithm called Generic Join [1] and extend it to work on incremental
// changes instead of just fully realized relations.
//
// The core idea behind Generic Join is that instead of breaking a query down
// into a set of binary joins on relations, we look at each unique variable in
// the query and have all of the relations that might say something about that
// variable do an intersection. Let's look at an example:
//
//  people(person-id, name)
//  dogs(person-id, dog-name, dog-age)
//
// Here we have two relations we want to join together: "people" and "dogs".
// The people relation has two fields that are represented by the variables
// "person-id" and "name." The dogs relation has three fields: "person-id",
// "dog-name", and "dog-age." In postgres, we'd take these two relations and do
// a hash or merge join based on the first column of each. In generic join we
// look at all the variables we need to solve for, in this case four of them,
// and then ask each relation which variable they could propose values for.
// These proposals include not just what variable this relation could solve
// for, but also an estimate of how many values the variable would have. In the
// interest of doing the least amount of work possible, we select the proposal
// with the smallest estimate and then for each proposed value of the variable,
// we ask all the other relations if they "accept" the value.  If they do, we
// recursively solve for the rest of the variables in depth-first fashion.
//
// In this algorithm, each relation acts as a constraint on the space of
// valid solutions. We don't just look at every row in the people table or
// every row in the dogs table, but instead look at the unique values per
// variable given some set of already solved variables. We call that
// solved set of variables a "prefix". So when we ask a constraint to propose
// values, we hand it the prefix and ask it which variable it would solve for
// next. We then ask each constraint if they accept the new prefix and continue
// to solve for the rest of the variables. By selecting the proposal with the
// smallest estimate, we can make some interesting guarantees about the upper
// bound [2] of the work we will do to satisfy our join and we side step the
// need for the insanely complex query planners that exist in most commercial
// databases. An interesting aspect of this algorithm is that it's basically
// making planning decisions for every unique value of a variable, which means
// that it is resilient to the high skew you often end up with in real-world
// data.
//
// So the key parts of Generic Join are prefixes, constraints, and proposals,
// which we'll start to layout below. We'll talk more about the ways we have
// to change Generic Join to make it work incrementally later.
//
// [1]: Generic Join is presented in "Skew Strikes Back: New Developments in
//      the Theory of Join Algorithms" https://arxiv.org/abs/1310.3314
// [2]: "Worst-case Optimal Join Algorithms "https://arxiv.org/abs/1203.1952


~~~

## cqrs-server

Doing things similar to Eve, but using onyx, kafka, and datomic.

- [cqrs-server.git](https://github.com/Yuppiechef/cqrs-server) `[:code]`

- [Introduction to cqrs-server](http://yuppiechef.github.io/cqrs-server/) `[:blog]`


## Dedalus
[Dedalus: Datalog in Time and Space](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-173.pdf) `[:research]`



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

- [Foundations of Differential Dataflow](https://users.soe.ucsc.edu/~abadi/Papers/differential_revision-app.pdf) `[:research]`

- [Naiad: A Timely Dataflow System](http://delivery.acm.org/10.1145/2530000/2522738/p439-murray.pdf?ip=45.37.162.8&id=2522738&acc=OA&key=4D4702B0C3E38B35%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35%2EC42B82B87617960C&CFID=752904708&CFTOKEN=76767327&__acm__=1492653193_d9c265e37f391ee307bedb9d3d6a1cf9) `[:research]` [[alt](http://dl.acm.org/citation.cfm?id=2522738)]

- [Traceable Data Types](http://people.cs.uchicago.edu/~duru/papers/traceable-pldi10.pdf) `[:research]` Very similar approach to diff dataflow, but more functional.

## Differential/Neural Computation

- [Programming with a differentiable Fourth Interpreter](https://www.google.com/url?sa=t&source=web&rct=j&url=https://arxiv.org/pdf/1605.06640&ved=2ahUKEwjv8M23uMnYAhWox4MKHb5iDacQFjABegQICBAB&usg=AOvVaw2xPwgyTcqfBMOEDjfCeX9n) `[:research]` This paper presents a completely numerically differentiable, fourth interpreter. This allows the engineer to provide prior data and parts of the code which they would like approximated. Using the same techniques for optimizing a neural network (it's built on tensorflow) the interpreter is able to approximate the specified unit of code. While not directly related to stream processing this paper sheds some light on the properties that one desires in a derivative, namely being able to use the derivative to incorporate prior knowledge to approximate unknown units of code.

- [End-to-End Differentiable Proving](https://arxiv.org/pdf/1705.11040.pdf) `[:research]` A differentiable technique for representing atoms as dense vectors and chaining them via recursive combination. The result is a structure that represents the relationship between the atoms in a way that is differentiable with respect to the particular representation of the relationship. This allows us to optimize the representation. In the context of streaming data, it may be interesting to apply the same technique to deduce stream processing primitive which exposes datoms which satisfies the demands an given query.


- 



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

