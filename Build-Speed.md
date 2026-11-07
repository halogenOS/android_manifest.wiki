A build spent much of its time on work other than compiling. Scheduling steps, analyzing dependencies, checking files
before the first step starts, and rerunning steps that had nothing to rebuild all added up. The changes below cut that
overhead or ran it in parallel.

**Dependency tracking outside the source tree.** siso did not record dependencies for outputs stored outside it, so
every build rescheduled all 166,000 steps. After the fix, a repeat build finishes with 0 steps.

**Scheduling latency.** siso stat'ed every source file in series before the first step. Running stats in parallel
dropped scheduling of 5.4 million nodes from 32 minutes to under two. A separate check of all stored output files also
ran before any step could start. Workers now size by throughput and each file defers its check to first use, cutting
time to the first step from 68 seconds to 32.

**Deps log loading.** The deps log (645 MB) loaded in 35 seconds because each append copied the whole record list.
Factor growth, direct decoding and parallel reads brought it under nine seconds.

**Memory-aware step execution.** siso ran one step per CPU. Builds were killed when large steps overlapped in memory.
Steps now adjust from free memory and CPU, using per-step cgroups and persisted memory peaks.

**Input prefetching.** A prefetch reader now loads inputs for upcoming steps into the page cache, so they are in memory
when the step runs.

**Soong glob overhead.** Soong globs sent 75,000 stats for three tree-wide patterns, one directory at a time. Globs now
read each directory once, cache results, and walk in parallel. A single glob dropped from 12 to 1.6 seconds. The check
that follows reuses the finder's stats instead of repeating 156,000 of them, dropping from 7.8 to 1.9 seconds.

**soong_build memory.** soong_build reached 54 GB without a memory limit. A soft limit at half of physical memory keeps
it at 31 GB.

**Release-config flag reading.** release-config read 1,250 flag files two at a time. 32 readers brought it from 21
seconds to 720 ms. A wildcard BoardConfig.mk lookup dropped lunch dumpvars from 49 to 14 seconds.

**File server serialization.** File lookups in one parent directory were serialized by the file server. Strided dispatch
cut the finder probe from 10 to 8 seconds and siso source stats from 3.4 to under one second.

**Kati and Ninja generation.** Kati used one CPU and parsed 676 MB of C/C++ export lists that nothing compiled. Parallel
writes and numbered export lists shrank the Ninja file from 1,010 MB to 337 MB.

**Kati stamp checking.** The Kati stamp check expanded 11,806 globs in series. Checking on every CPU dropped it from 24
to 6.5 seconds.

**Kati symbol table.** Kati's symbol table spent 13% of CPU interning and 7.6% destroying diagnostic messages. An
open-addressing table cut about 12%.

**Sandboxed step reruns.** A change to sbox reran 110,000 steps because each overwrote its outputs with a new mtime.
Sandboxed rules now pass `--write-if-changed` and are marked restat.

**Copy and link overhead.** Copy steps ran a shell at 3.4 seconds each for a few kilobytes. siso now copies in-process.
SDK links depended on the full NDK copy set; they now reference stubs where Soong built them.

**Linker debug info.** Linking soong_build included 11 MB of DWARF in a 62 MB binary. Go programs now link with `-w`.

**Kernel rebuild checks.** The kernel step took over an hour with nothing to rebuild because git rehashed 78,000 files
on the network mount. `core.checkStat=minimal` brought `git status` from two minutes to three seconds. Parallel reads
cut the input check from nine to under four minutes.

**Signing and packaging.** A no-change signing run still checked all 675,000 stored files. It now checks only the delta
directory and derives the date from file mtimes. The target-files intermediate used full deflate. It now uses level 0,
and the final package stays compressed.
