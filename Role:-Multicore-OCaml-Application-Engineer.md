As OCaml 5.0 with shared-memory parallelism support is on the horizon, we are ready to build full-fledged OCaml applications that take advantage of the parallelism opportunities. Specifically, the focus is on the [Tezos blockchain](https://tezos.com/) to improve the transaction throughput utilising the parallelism support. We believe that adding parallelism support to a complex project such as the Tezos shell would set a precedent for how other projects should utilise parallelism support and help identify pain points that the Multicore OCaml team and the wider community can address.

We are looking for an experienced engineer (3y+) to build parallel applications using the Multicore OCaml compiler. Ideally, you will have:

## Qualifications & Experience
*(You don’t have to fill 100% of the qualifications to apply.)*

* Excellent knowledge and hands-on experience developing parallel programs in any language.
* Experience with the OCaml language, or other functional programming languages.
* Experience in analysing benchmarks and application performance.
* Track record of building production quality software.
* Demonstrable open source contributions are a plus, but not required.
* Good communication skills in English; English is the corporate language.
* Experience of working in multidisciplinary teams.

## Responsibilities

* Ecosystem Engineering
  + Build and maintain Tezos node using the Multicore OCaml compiler.
  + Add Tezos related packages to the OCaml CI
  + Investigate CI failures and report issues to appropriate teams
* Parallelising
  + Work with the Tezos developers to identify the opportunities for parallelism in the Tezos shell.
  + Utilise Multicore OCaml parallelism support (specifically Lwt offloading mechanism) to offload compute-intensive tasks such as crypto and serialisation to spare cores.
  + Work with the Irmin/Tezos storage team to add parallelism to storage tasks. 
* Benchmarking
  + Work with the Tezos developers and Irmin team to identify relevant benchmarks. 
  + Implement those benchmarks for Tezos, and work with the benchmarking team to include them in [sandmark](https://github.com/ocaml-bench/sandmark) and continuous benchmarking infrastructures.
* Research
  + Build a direct-style Tezos shell using the [eio](https://github.com/ocaml-multicore/eio), next-generation effect-based direct-style io library.
  + Work with researchers to implement deterministic parallelism support in the Tezos protocol core. 