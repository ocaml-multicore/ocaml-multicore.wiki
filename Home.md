Welcome to the Multicore OCaml development wiki! The goal of Multicore OCaml is to add concurrency and shared-memory multicore parallelism to OCaml. The sidebar has links to design/implementation notes. Below is a collection of resources elsewhere on the web relating to Multicore OCaml development.

## Getting Started

There is an OPAM remote in [ocaml-multicore/multicore-opam](https://github.com/ocaml-multicore/multicore-opam) that provides new compiler switches with the multicore-enabled functionality.  See the [README](https://github.com/ocaml-multicore/multicore-opam/blob/master/README.md) for instructions.

## Papers

* [Retrofitting Effect Handlers onto OCaml](https://kcsrk.info/papers/retro-concurrency_pldi_21.pdf), PLDI, June 2021: Describes the design and evaluation of a full-fledged efficient implementation of effect handlers for OCaml.
* [Parallelising your OCaml code with Multicore OCaml](https://github.com/ocaml-multicore/multicore-talks/blob/master/ocaml2020-workshop-parallel/multicore-ocaml20.pdf), OCaml Workshop, August 2020: A tour on developing parallel programs with Multicore OCaml.
* [Retrofitting Parallelism onto OCaml](https://kcsrk.info/papers/retro-parallel_icfp_20.pdf), ICFP, August 2020: Deep dive into Multicore GC design. 
* [Multicore OCaml memory model](http://kcsrk.info/papers/pldi18-memory.pdf), PLDI, June 2018: Describes the memory model for multicore OCaml programs. This memory model is much simpler than existing language memory models such as Java or C/C++11 without sacrificing performance. 
* [Concurrent System Programming with Effect Handlers](http://kcsrk.info/papers/system_effects_feb_18.pdf), TFP, February 2018: Using effect handler for writing concurrent programs that interacts with the operating system.
* [Multicore OCaml](https://ocaml.org/meetings/ocaml/2014/ocaml2014_1.pdf), OCaml workshop, September 2014.

## Blog Posts

* [Adapting the OCaml Ecosystem for Multicore OCaml](https://segfault.systems/blog/2021/adapting-to-multicore/), August 2021: Takes readers through changes necessary for a smooth trasition to Multicore.
* [Introducing parallelism in Lwt with Multicore OCaml](https://sudha247.github.io/2020/10/01/lwt-multicore/), October 2020: Introduction to experimental multicore Lwt primitives for offloading CPU intensive tasks.
* [Effective concurrency with Algebraic Effects](http://kcsrk.info/ocaml/multicore/2015/05/20/effects-multicore/), May 2015: A gentle introduction to concurrency story of Multicore OCaml.
* [Pearls of Algebraic Effects and Handlers](http://kcsrk.info/ocaml/multicore/effects/2015/05/27/more-effects/), May 2015: More examples illustrating the power of algebraic effects and handlers abstraction.
* [Multicore Runtime](https://github.com/ocamllabs/compiler-hacking/wiki/OCaml-Multicore-Runtime), March 2014: Initial design document for multicore OCaml. The concurrent minor collector is no longer actively developed, stop-the-world parallel minor collector is the default one.

## Talks

* [Experiences with Effects in OCaml](https://icfp21.sigplan.org/details/ocaml-2021-papers/16/Experiences-with-Effects), August 2021. ([video](https://watch.ocaml.org/videos/watch/74ece0a8-380f-4e2a-bef5-c6bb9092be89))
* [Parafuzz: Coverage-guided Property Fuzzing for Multicore OCaml programs](https://icfp21.sigplan.org/details/ocaml-2021-papers/9/Parafuzz-Coverage-guided-Property-Fuzzing-for-Multicore-OCaml-programs), August 2021. ([video](https://watch.ocaml.org/videos/watch/c0d591e0-91c9-4eaa-a4d7-c4f514de0a57))
* [Adapting the OCaml Ecosystem for Multicore OCaml](https://icfp21.sigplan.org/details/ocaml-2021-papers/7/Adapting-the-OCaml-ecosystem-for-Multicore-OCaml), August 2021. ([video](https://watch.ocaml.org/videos/watch/629b89a8-bbd5-490d-98b0-d0c740912b02))
* [Effective Programming in OCaml](https://kcsrk.info/slides/jet_brains_21.pdf), April 2021. ([video](https://www.youtube.com/watch?v=plFFZcqBOyk))
* [Multicore OCaml -- what's coming in 2021](https://speakerdeck.com/kayceesrk/multicore-ocaml-whats-coming-in-2021), December 2020. ([video](https://www.youtube.com/watch?v=mel76DFerL0))
* [Parallelising your OCaml code with Multicore OCaml](https://github.com/ocaml-multicore/multicore-talks/blob/master/ocaml2020-workshop-parallel/slides-with-speaker-notes.pdf), August 2020. ([video](https://www.youtube.com/watch?v=Z7YZR1q8wzI))
* [Retrofitting parallelism onto OCaml](https://speakerdeck.com/kayceesrk/retrofitting-parallelism-onto-ocaml), August 2020. ([video](https://www.youtube.com/watch?v=9ClMPz7QaIs))
* [A deep dive into Multicore OCaml GC](https://speakerdeck.com/kayceesrk/multicore-ocaml-gc), June 2017.
* [Reagents: Lock-free programming for the masses](https://speakerdeck.com/kayceesrk/reagents-lock-free-programming-for-the-masses), August 2016. ([video](https://www.youtube.com/watch?v=qRWTws_YPBA)).
* [Arrows and Reagents](https://speakerdeck.com/kayceesrk/arrows-and-reagents), March 2016.
* [Concurrent & Multicore OCaml: A deep dive](https://speakerdeck.com/kayceesrk/concurrent-and-multicore-ocaml-a-deep-dive), January 2016.
* [Effective Concurrency with Algebraic Effects](http://kcsrk.info/slides/OCaml15.pdf), OCaml Workshop, September 2015.
* [Multicore OCaml](https://www.cl.cam.ac.uk/~sd601/papers/multicore_slides.pdf), OCaml workshop, September 2014. ([video](https://www.youtube.com/watch?v=FzmQTC_X5R4&list=UUP9g4dLR7xt6KzCYntNqYcw)).

## Libraries

* [Domainslib](https://github.com/ocaml-multicore/domainslib): Parallel programming library for Multicore OCaml.
* [Reagents](https://github.com/ocamllabs/reagents): A composable lock-free synchronization library for Multicore OCaml.
* [Eio](https://github.com/ocaml-multicore/eio): Effects based parallel IO for Multicore OCaml.
* [Lockfree](https://github.com/ocaml-multicore/lockfree): Lockfree data structures for Multicore OCaml.

## Tutorials

* [Parallel Programming tutorial](https://github.com/ocaml-multicore/parallel-programming-in-multicore-ocaml): Tutorial on Multicore OCaml parallel programming with domainslib. 
* [CUFP Effect Handlers tutorial](https://github.com/ocamllabs/ocaml-effects-tutorial): A tutorial that aims to teach how to program with effect handlers in OCaml.

## Other Repos

* [effects-examples](https://github.com/kayceesrk/ocaml-eff-example): A collection of algebraic effects and handlers examples.
* [sandmark](https://github.com/ocaml-bench/sandmark/): A benchmark suite for sequential and parallel OCaml programs. 
* [multicore-opam](https://github.com/ocaml-multicore/multicore-opam): An OPAM repo for multicore OCaml specific libraries.

 