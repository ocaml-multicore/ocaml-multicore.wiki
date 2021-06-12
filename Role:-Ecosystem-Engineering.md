As we get closer to OCaml 5.0 with Multicore support, there is a need to _**ensure that the multicore support works well with the rest of the ecosystem**_. The ecosystem includes the open-source tools and libraries maintained by the Multicore team as well as the wider ecosystem. We have built a number of tools to assist with the task at hand. The ecosystem engineering tools for multicore are:

* [OPAM Health Check](http://check.ocamllabs.io:8082/) shows the result of building the packages from the [OPAM repo](https://opam.ocaml.org/packages/). The table shows the result of building the package and running its opam tests (if present) on the [stock OCaml compiler](https://github.com/ocaml/ocaml) and the domains-only version of the multicore compiler. Any failure in the multicore column with a success in the stock column must be investigated.
* [Multicore OCurrent CI](https://multicore.ci.ocamllabs.io:8100/) tests a matrix of blessed packages that the multicore team considers important for the ecosystem. Unlike OPAM health check, the packages and the compiler variants may be unreleased and part of other development branches in Github. This tool builds the workflow as a dependency graph of individual build tasks. The individual tasks will be rebuilt on demand when the corresponding item being tracked (say the branch on Github) is updated. 

The ecosystem engineering tasks for multicore are:

1. Monitor [OPAM Health Check](http://check.ocamllabs.io:8082/) and [Multicore OCurrent CI](https://multicore.ci.ocamllabs.io:8100/).
2. Identify failures: for OPAM health check -- works on stock, fails on multicore; for OCurrent CI -- red boxes in the workflow. 
3. Triage the failure to identify whether it is a failure in the library or the multicore compiler.
4. File issues in the corresponding Github repos.
5. Propose fixes (as PRs) to the libraries and the compiler if they are small.