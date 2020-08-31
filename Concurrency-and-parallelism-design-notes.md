## Concurrency and parallelism

There are two important types of computation that multicore OCaml is trying to better support:
 - _Concurrency_ is how we partition multiple computations such that they can run in overlapping time periods rather than strictly sequentially. OCaml already has excellent support for concurrency in a single heap – for example explicitly via user libraries such as [Lwt](https://github.com/ocsigen/lwt) or [Async](https://github.com/janestreet/async). The venerable OCaml [Thread module](https://caml.inria.fr/pub/docs/manual-ocaml/libref/Thread.html) is also a fine way to express concurrent computations, as each of them run with their own thread of control flow.
 - _Parallelism_ is the act of running multiple computations simultaneously, primarily by using multiple cores on a multicore machine.

There are some existing mechanisms to support concurrency and parallelism in OCaml:

| System | Concurrency | Parallelism |
| -------| ------------| ------------ |
| OCaml 4.11 [Thread](https://caml.inria.fr/pub/docs/manual-ocaml/libref/Thread.html) module | Direct-style code can run concurrently, using pthreads | OCaml runtime lock, so C threads run in parallel to a single OCaml thread |
| Lwt / Async | Code needs to use [monadic interface](https://dev.realworldocaml.org/concurrent-programming.html) | Single threaded but interleaves IO in parallel |
| [Functory](http://functory.lri.fr/About.html) | Code needs to use [Functory modules](http://functory.lri.fr/Mini-Tutorial.html) for concurrent operations like map | Runs on multiple runtimes (on same host or distributed) |

The solutions do not allow direct-style concurrency with OCaml code running on parallel cores.  The multicore OCaml project aims to solve this limitations and allow shared-memory parallel OCaml code to be written in a direct style.

## Domains and fibers/effects

There are currently two implemented parallelism & concurrency abstractions in multicore:

 - _Domains_ execute in parallel and are fairly heavyweight coming with their own minor heap and the synchronization required to manage a multicore minor and major GC. The [domainslib](https://github.com/ocaml-multicore/domainslib) library makes it easy to use domains to do parallel computations.
 - _Fibers (exposed through effects)_ are light weight execution contexts with dynamic stacks that allow for flexible concurrency. Fibers are created and scheduled using effects. The continuations can be passed between domains allowing for complex schedulers to be constructed on top of the multicore runtime. For more on using effects to write concurrent systems see the articles [here](https://github.com/ocaml-multicore/ocaml-multicore/wiki#articles).

*Note: the below is the workplan agreed with the core OCaml team, and subject to change as we progress through the upstreaming process.  Contact us if it's problematic for some reason for your usecase.*

The plan is to upstream this in chunks to mainline OCaml.  Firstly, OCaml 5.0 will have the runtime pieces to unlock the ability to have multiple parallel threads of execution using a shared-memory runtime.  This version will _not_ have the concurrency support via effects, which we will integrate into a subsequent version of OCaml.  However, the parallel runtime will allow many of the existing concurrency mechanisms to start taking advantage of some parallelism via explicit invocation.

| System | Concurrency | Parallelism |
| -------| ------------| ------------ |
| Multicore OCaml (fork of OCaml, not upstream) | Concurrency via [effects](https://github.com/ocaml-multicore/effects-examples) integrated into language | Parallelism via [Domain per CPU](https://github.com/ocaml-multicore/domainslib) | 
| Upstream OCaml 5.0 (working title) | No specific support beyond Thread yet | Parallelism via [Domain per CPU](https://github.com/ocaml-multicore/domainslib) |
| Upstream OCaml 5.1+ | TBD | Parallelism via [Domain per CPU](https://github.com/ocaml-multicore/domainslib) |

## FAQ
### _What about the Thread module?_
Currently multicore does not have a functioning Thread implementation (work is ongoing see [#357](https://github.com/ocaml-multicore/ocaml-multicore/issues/357) & [#100](https://github.com/ocaml-multicore/ocaml-multicore/issues/100)). 
We are implementing systhreads with pthreads sharing a domain as described in issue [#357](https://github.com/ocaml-multicore/ocaml-multicore/issues/357) and implemented in PR [#381](https://github.com/ocaml-multicore/ocaml-multicore/pull/381) this will give a compatibility abstraction in addition to domains and fibres/effects:
 - each pthread sharing a domain (or domain-execution-context / "dec"): is a concurrency abstraction that allows for blocking system and C-library calls. They are less heavyweight than domains because only one dec (that is pthread sharing a domain) can be executing OCaml code in a domain at a given time. This sharing of the domain and scheduling between decs is done at the C level using the `caml_enter_blocking_section` / `caml_leave_blocking_section` calls.

It is currently open what the story is for the legacy Thread module beyond a compatibility layer and how its primitives should interwork with domains and effects/fibers.

### _What happens with blocking (C) calls?_
The current situation is:
 - A domain will block if a blocking call is made. In particular no scheduling of other computations occurs.
 - Since a domain will block if a blocking call is made, this means that if a fiber enters a blocking C call then any scheduling done in that domain will block until the call returns. 

This is an area subject to ongoing work, for example see [#100](https://github.com/ocaml-multicore/ocaml-multicore/issues/100). One idea is that it could be desirable to present blocking C calls as effects; thus allowing rich schedulers to be written outside the runtime.

### How many domains should run on a host?

The GC is designed to work best when `num_domains <= num_cores`, as the runtime has additional state per-domain to manage the garbage collector.  There are synchronisations required between domains during a minor collection and the end of a major cycle.  Therefore, although domains map to system (p)threads, they are considered a more heavyweight abstraction in OCaml.