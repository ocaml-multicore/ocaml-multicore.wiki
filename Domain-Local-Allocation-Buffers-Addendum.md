Domain-Local Buffers, implementation report
==

After discussions, we decided to temporarily set aside the work on Domain-Local
Buffers.

## Description

The aim of this feature was to replace the current minor heap allocation strategy.

The current strategy involved using `mmap` to reserve a large minor heap segment,
and split it evenly across domains. Said domains will then decommit and commit the said
area during the domain's setup.

The goal of Domain-Local Allocations Buffers was to replace this mechanism by
using instead a large minor heap segment that would be shared across domains by
using a pointer bumping logic:

The now `global_minor_heap` is shared by all domains, and we keep track of its usage
through an allocation pointer `global_minor_heap_ptr`.

At startup, this segment is reserved (through `mmap`) and the `global_minor_heap_ptr` is set
to the beginning of this area.

When a domains needs minor heap space (either during domain setup, or if the domain is running
out of its currently assigned segment):

- The domain checks if there's enough space in the `global_minor_heap`.
(checking if `global_minor_heap_ptr` can accommodate one more segment before running beyond the end of `global_minor_heap`.)
	- If there is enough space, we can bump the allocation pointer (through a *CAS*) and return this new segment to the domain.
	  (`decommitting` and `committing` the range in the process.)
	- If there is not, we trigger a minor_collection, which will result `global_minor_heap` to be emptied and `global_minor_heap_ptr` to be reset.

## Assumptions

Assumptions are that by allowing a domain to reclaim multiple minor heap segments before forcing a minor collection,
we can reduce the number of minor collections (and reduce early promotion of values to the major heap) and see overall performance improvements.

Especially in circumstances where the allocation rate of domains is not consistent across the program,
and some domains are more greedy than others.

## Initial implementation
The initial implementation lies here: [sadiqj/ocaml-multicore#dlabs_4.12](https://github.com/sadiqj/ocaml-multicore/tree/dlabs_4.12)

Benchmark results for this implementation showed that, while we indeed managed to cut down the number of minor collections in most instances,
we were seeing slowdowns in a few select benchmarks. (`test_decompress_multicore` and `spectralnorm2`)

More specifically, a higher core count seemed to inflict a heavier penalty on the program; 
some results [here](https://github.com/ocaml-multicore/ocaml-multicore/pull/508#issuecomment-836692108).

We did not see any evidence at this stage that this penalty was induced by the runtime code.

## Experimenting with `malloc`

Replacing the usage of `mmap` and the `commit/decommit` mechanism by `malloc`: [ctk21/ocaml-multicore#ctk21_dlabs_4.12_malloc](https://github.com/ctk21/ocaml-multicore/tree/ctk21_dlabs_4.12_malloc)

@ctk21 emitted the hypothesis that perhaps we were mishandling the `mmap` portion of our code,
and wanted to verify what would happen if we were to rely on `malloc` (be it the standard implementation, or an external implementation like `mimalloc` and friends.)
We did not see improvements (besides very slight ones for `test_decompress_multicore`); results [here](https://github.com/ocaml-multicore/ocaml-multicore/pull/508#issuecomment-838108839).

Looking into `perf` results for `spectralnorm2` (64 cores, on `sherwood`, Zen2 AMD machine),
we noticed the cache-miss rate was considerably higher for the `dlabs` branch than it was for our baseline branch.

```
ctk21@sherwood:~/sandmark_big_dlabs$ chrt -r 1 perf stat -e cycles,cache-misses _build/4.12.0+domains+effects+dlabs_malloc2_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 64 32_768 Performance counter stats for '_build/4.12.0+domains+effects+dlabs_malloc2_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 64 32_768':
	2,550,731,095,062 cycles
	2,670,389,861     cache-misses

	13.273721149 seconds time elapsed

	834.109517000 seconds user
	6.017467000 seconds sys
```

```
ctk21@sherwood:~/sandmark_big_dlabs$ chrt -r 1 perf stat -e cycles,cache-misses _build/4.12.0+domains+effects_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 64 32_768 Performance counter stats for '_build/4.12.0+domains+effects_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 64 32_768':
	1,202,709,490,460  cycles
	841,228,262      cache-misses
	6.581756895 seconds time elapsed
	406.963225000 seconds user
	6.194872000 seconds sys
```

[AMD uprof](https://developer.amd.com/amd-uprof/#download) seemed to indicate that the *load latency* was indeed very high:
```
LOAD_LATENCY (64 domains, spectralnorm2 32_768)
              baseline   dlabs
fun_561       7494       4112343
fun_567       7033       4793278
eval_A_222    6131       821740
```
(excerpt from [the complete uprof reports](https://gist.github.com/Engil/50931836eef6520cb13aa892c340620d))

The hypothesis is that the current design performs better because when a domain is spawned,
the minor heap segment is right away committed by the domain's own thread:
```c
    if(caml_reallocate_minor_heap(initial_minor_heap_wsize) < 0) {
      goto reallocate_minor_heap_failure;
    }
```
```c
   int caml_reallocate_minor_heap(asize_t wsize) {
	// more
	if(caml_reallocate_minor_heap(initial_minor_heap_wsize) < 0) {
      goto reallocate_minor_heap_failure;
    }
```
And this operation is likely to happen on the same NEW core the domain will be effectively executing code,
improving locality. (and thus load latency).

## More performance counters and prefetching

@sadiqj extracted more performance counters in the following run. (`256k` minor heap)

```
 Performance counter stats for '_build/4.12.0+domains+effects_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 36 32_768':   268,218,523,880      mem_uops_retired.all_stores                                     (28.53%)
    16,598,067,903      L1-dcache-load-misses                                         (28.53%)
    16,574,669,938      L1-dcache-load-misses                                         (28.55%)
        27,210,848      LLC-load-misses                                               (28.56%)
         9,634,800      LLC-store-misses                                              (28.58%)
        42,195,220      offcore_requests.demand_rfo                                     (28.60%)
         4,443,631      mem_load_uops_l3_hit_retired.xsnp_hit                                     (28.60%)
        13,363,811      mem_load_uops_l3_hit_retired.xsnp_hitm                                     (28.61%)
       162,033,403      mem_load_uops_l3_hit_retired.xsnp_none                                     (28.59%)
           421,996      mem_load_uops_l3_miss_retired.remote_fwd                                     (28.58%)
         5,731,798      mem_load_uops_l3_miss_retired.remote_hitm                                     (28.56%)
           140,190      mem_load_uops_l3_miss_retired.remote_dram                                     (28.55%)
         8,644,038      mem_load_uops_l3_miss_retired.local_dram                                     (28.55%)
		 15.560662277 seconds time elapsed

Performance counter stats for '_build/4.12.0+domains+effects+dlabs_1/benchmarks/multicore-numerical/spectralnorm2_multicore.exe 36 32_768':   268,555,544,220      mem_uops_retired.all_stores                                     (28.52%)
    16,545,981,735      L1-dcache-load-misses                                         (28.51%)
    16,544,918,346      L1-dcache-load-misses                                         (28.51%)
        94,711,677      LLC-load-misses                                               (28.54%)
        10,049,869      LLC-store-misses                                              (28.57%)
        58,923,841      offcore_requests.demand_rfo                                     (28.59%)
         4,810,524      mem_load_uops_l3_hit_retired.xsnp_hit                                     (28.61%)
        16,165,543      mem_load_uops_l3_hit_retired.xsnp_hitm                                     (28.62%)
       109,149,218      mem_load_uops_l3_hit_retired.xsnp_none                                     (28.62%)
           420,383      mem_load_uops_l3_miss_retired.remote_fwd                                     (28.59%)
         2,626,028      mem_load_uops_l3_miss_retired.remote_hitm                                     (28.60%)
         1,067,082      mem_load_uops_l3_miss_retired.remote_dram                                     (28.57%)
        26,905,402      mem_load_uops_l3_miss_retired.local_dram                                     (28.54%)
		22.228154574 seconds time elapsed
```

An attempt was made to try to do prefetching ahead of the allocation pointer at [sadiqj/ocaml-multicore#dlabs_prefetch](https://github.com/sadiqj/ocaml-multicore/tree/dlabs_prefetch)
It did not seem to help us getting fewer cache misses.

The perf results shows us an increase in `remote_dram` accesses on *DLABs*, but
this could be more of a symptom of the higher rate of L3 cache misses rather than a NUMA issue.

The `hitm` rate is roughly the same between the two variants, indicating that
it may not be related to cache lines having to be transferred across cores.

Moreover, the *LLC-load-misses* seems to hint at their sources being regular OCaml fields accesses.

## Conclusion

It is still unclear what is the source of the performance issues we are witnessing with *DLABs*.

It seems like the current minor heap allocation methodology leads to better locality
and cache coherence on programs with a larger number of cores.
This may be related to how a domain will `decommit` and `commit` it own minor heap
range at domain startup, most of the time on the same core it will effectively run on. (improving locality.)

*DLABs* current design seems to introduce cache coherence issues and remote
dram accesses (as outlined in the later perf reports.).


We see the DLABs branch having a loads more cache missed (L3): proportion,
slightly more goes to remote dram, but not a massive amount. Doesn't sounds like a NUMA problem.

We can see that cache line transfer is a componen: if we do prefetching,
the gap does gets smaller between baseline and dlabs.

Stealing something from another is overall not a good idea.

Java seems to get away with it in TLABs by combining prefetching, and having
minor heap segments per NUMA node. (assuming what we are witnessing is a
NUMA issue.).

Another thing that we witnessed: once we trip over a certain size for minor heap,
we get more remote dram accesses on the major heap.
The interactions within the runtime are complicated and the variations are subtle,
depending on the minor heap size.

## Future ?

- We may aim to increase the default minor heap sizing on our current design
  in order to get early promotion numbers down. (double the size?)

- Take the [prefetching](https://github.com/sadiqj/ocaml-multicore/tree/dlabs_prefetch)
  experiment, port it to the current Multicore design ?

- Have domains own a chunk of minor heap, but allow other domains to 'steal' heap 
  similar to [CILK](https://cilkplus.github.io/) style  work stealing?

- Understanding the rationale of the issues we are seeing on DLABs,
  we are bound to have similar issues down the path, and virtual memory tricks
  we have to employ may be plentiful.

- We currently reserve a massive virtual address space: we may want to make this
  either more dynamic or configurable through `OCAMLRUNPARAM`