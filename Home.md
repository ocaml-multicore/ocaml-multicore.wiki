Welcome to the Multicore OCaml development wiki! The goal of Multicore OCaml is to add concurrency and shared-memory multicore parallelism to OCaml. The sidebar has links to design/implementation notes. Below is a collection of resources elsewhere on the web relating to Multicore OCaml development.

## Getting Started

There is an OPAM remote in [ocamllabs/multicore-opam](https://github.com/ocamllabs/multicore-opam) that provides new compiler switches with the multicore-enabled functionality.  See the [README](https://github.com/ocamllabs/multicore-opam/blob/master/README.md) for instructions.

## Articles

* [Multicore OCaml memory model](http://kcsrk.info/papers/pldi18-memory.pdf), Jun 2018: Describes the memory model for multicore OCaml programs. This memory model is much simpler than existing language memory models such as Java or C/C++11 without sacrificing performance. 
* [Concurrent System Programming with Effect Handlers](http://kcsrk.info/papers/system_effects_feb_18.pdf), Feb 2018: Using effect handler for writing concurrent programs that interacts with the operating system.
* [Effective concurrency with Algebraic Effects](http://kcsrk.info/ocaml/multicore/2015/05/20/effects-multicore/), May 2015: A gentle introduction to concurrency story of Multicore OCaml.
* [Pearls of Algebraic Effects and Handlers](http://kcsrk.info/ocaml/multicore/effects/2015/05/27/more-effects/), May 2015: More examples illustrating the power of algebraic effects and handlers abstraction.
* [Multicore OCaml](https://ocaml.org/meetings/ocaml/2014/ocaml2014_1.pdf), OCaml workshop, Sep 2014.
* [Multicore Runtime](https://github.com/ocamllabs/compiler-hacking/wiki/OCaml-Multicore-Runtime), March 2014: Initial design document for multicore OCaml. The GC design mostly remains the same.

## Talks

* [A deep dive into Multicore OCaml GC](https://speakerdeck.com/kayceesrk/multicore-ocaml-gc), June 2017.
* [Reagents: Lock-free programming for the masses](https://speakerdeck.com/kayceesrk/reagents-lock-free-programming-for-the-masses), Aug 2016. ([video](https://www.youtube.com/watch?v=qRWTws_YPBA)).
* [Arrows and Reagents](https://speakerdeck.com/kayceesrk/arrows-and-reagents), Mar 2016.
* [Concurrent & Multicore OCaml: A deep dive](https://speakerdeck.com/kayceesrk/concurrent-and-multicore-ocaml-a-deep-dive), Jan 2016.
* [Effective Concurrency with Algebraic Effects](http://kcsrk.info/slides/OCaml15.pdf), OCaml workshop, Sep 2015.
* [Multicore OCaml](https://www.cl.cam.ac.uk/~sd601/papers/multicore_slides.pdf), OCaml workshop, Sep 2014. ([video](https://www.youtube.com/watch?v=FzmQTC_X5R4&list=UUP9g4dLR7xt6KzCYntNqYcw)).

## Libraries

* [Domainslib](https://github.com/ocaml-multicore/domainslib): Parallel programming library for Multicore OCaml.
* [Reagents](https://github.com/ocamllabs/reagents): A composable lock-free synchronization library for Multicore OCaml.
* [Eio](https://github.com/ocaml-multicore/eio): Effects based parallel IO for Multicore OCaml.

## Other Repos

* [effects-examples](https://github.com/kayceesrk/ocaml-eff-example): A collection of algebraic effects and handlers examples.
* [sandmark](https://github.com/ocaml-bench/sandmark/): A benchmark suite for sequential and parallel OCaml programs. 
* [multicore-opam](https://github.com/ocaml-multicore/multicore-opam): An OPAM repo for multicore OCaml specific libraries.
* [CUFP Effect Handlers tutorial](https://github.com/ocamllabs/ocaml-effects-tutorial): A tutorial that aims to teach how to program with effect handlers in OCaml. 