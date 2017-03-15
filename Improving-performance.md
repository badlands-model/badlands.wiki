We'd like pyBadlands to scale to very large machines (hundred of CPUs). Right now, it performs best with around 3-4 CPUs, and then performance *decreases* as you add more CPUs.

## Benchmarking experiments:

- [crater example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Crater)
- [delta example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Delta)
- [etopo example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Etopo)
- [flexure example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Flexure)
- [HRtest example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-HRtest)
- [Mountain example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Mountain)
- [Strikeslip example](https://github.com/badlands-model/pyBadlands/wiki/Benchmarking:-Strikeslip)

## Identified bottlenecks

* 160504: crater bottlenecking on gaussian filter, which doesn't seem to be parallelised
* 160504: HRtest bottlenecking on compute_flow::filling, which is not parallelised (this is an open research problem)
* 160504: in some cases, running a task on one core and broadcasting the result is slightly faster than running the task on all cores
* 160504: flowNetwork.py::SFD_receivers does a number of Allreduce calls, which accounts of ~20% of total execution time for smaller models. Try combining these.

## Switch to shared memory

A common operation that MPI is used for is partitioning a numpy array, doing work independently, then recombining the results (usually using the MPI_MAX operation).

Doing this work in a shared memory region might improve scalability.

It might be slower for machines with separate memory (i.e. nodes connected by a network rather than using the same physical RAM).

## Workload levelling

The current MPI code partitions works between the nodes and then hopes that the workloads between the nodes are even. The execution time for a task split in this way is the *worst-case* execution time of all of the nodes.

1. Is this an issue? Are nodes sitting idle?
2. Split work into smaller chunks and allocate it more flexibly to even out the workload between nodes

## Restructure 

Rearrange ops to encourage overlapping/async operations. This would involve looking at what dependencies exist and 'unravelling' them so that more work can be done simultaneously

Critically, the major dependency is that time step N+1 depends on the result of time N. There might be opportunities for optimisation where e.g. we know data at time N will not change and so we can start on time N+1's processing early.

Writing output is a good opportunity for async processing. We can save the results at time N and write its output in the background while time N+1 is calculating. (Writing output is very slow at the moment.)

# Stuff that would improve single-node performance

* The benchmark machine (Xeon X5675) has a lot of cores but does not have great single-core performance compared with more recent CPUs.

# Misc

* The benchmark machine is dual-socket; we might see better multicore performance from a machine with more cores in a single package (such as those at NCI) rather than one with more sockets.
* Similar to above, we run the benchmarks on a VM under OS X. We don't have great control over CPU affinity; locking the processes to a single CPU package would probably improve performance.

# Lessons learned

## Multi-CPU tasks under VirtualBox do not scale well.

Same hardware (Mac Pro dual X5697 32GB RAM), but running under VirtualBox 5.0.18 vs. running Ubuntu 14.04 on native hardware.

[[images/virtualbox-vs-native.png]]

## When interfacing Python and FORTRAN code, ensure that data types match

See https://github.com/badlands-model/pyBadlands/commit/0c3acd2f44de19363d8cd539363770d843178e7b

In this case, a numpy array of type 'int' was used as input to an INTEGER argument in FORTRAN code. On a 64-bit system, numpy's 'int' is an int64, but FORTRAN INTEGER is 32 bits. A lot of time was spent copying and converting the arrays back and forth.

## When interfacing Python and FORTRAN code, use FORTRAN order for multidimensional arrays

See https://github.com/badlands-model/pyBadlands/commit/65326be32ef146a71630180c0c2ab3f1baeafaab

Like above, when the FORTRAN code is called, numpy converts from the numpy array to the FORTRAN array. Even though the data size is the same (int32) the layout is different (row-major vs. column-major) necessitating a complete copy and reordering of the array. This is where around half of the execution time was spent.