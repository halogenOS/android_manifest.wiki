A build spent much of its time on work other than compiling. Scheduling steps, analyzing dependencies, checking files
before the first step starts, and rerunning steps that had nothing to rebuild all added up. The changes below cut that
overhead or ran it in parallel.

**Dependency tracking outside the source tree.** siso did not record dependencies for outputs stored outside it, so
every build rescheduled all 166,000 steps. After the fix, a repeat build finishes with 0 steps.

Commits: [build/siso a1fb7a7], [build/soong 1e8564b], [build/soong 3fced42], [external/xos fd1c512],
[external/xos f428e88], [build/siso 607980c], [build/siso e53b2fc], [build/siso 0275dfb], [build/soong e268a42],
[build/blueprint b753706], [build/blueprint 6aec609].

**Scheduling latency.** siso stat'ed every source file in series before the first step. Running stats in parallel
dropped scheduling of 5.4 million nodes from 32 minutes to under two. A separate check of all stored output files also
ran before any step could start. Workers now size by throughput and each file defers its check to first use, cutting
time to the first step from 68 seconds to 32.

Commits: [build/siso aa17e0f], [build/siso f3573a1], [build/siso e1f5bf6], [build/siso 908251d].

**Deps log loading.** The deps log (645 MB) loaded in 35 seconds because each append copied the whole record list.
Factor growth, direct decoding and parallel reads brought it under nine seconds.

Commits: [build/siso 709ab3a], [build/siso 6ef85ea].

**Memory-aware step execution.** siso ran one step per CPU. Builds were killed when large steps overlapped in memory.
Steps now adjust from free memory and CPU, using per-step cgroups and persisted memory peaks.

Commits: [build/siso f3573a1], [build/siso 2f88ed2], [build/siso 9ef8d29], [build/siso bc1f989], [build/siso 0d6987d],
[build/siso 2777eb8], [build/siso ca3201c], [build/siso bc83110], [build/siso 3382840], [build/siso aaba837],
[build/soong ea38e5e], [build/soong f0d9121], [external/xos 3cbf1d3].

**Input prefetching.** A prefetch reader now loads inputs for upcoming steps into the page cache, so they are in memory
when the step runs.

Commits: [build/siso f3573a1].

**Soong glob overhead.** Soong globs sent 75,000 stats for three tree-wide patterns, one directory at a time. Globs now
read each directory once, cache results, and walk in parallel. A single glob dropped from 12 to 1.6 seconds. The check
that follows reuses the finder's stats instead of repeating 156,000 of them, dropping from 7.8 to 1.9 seconds.

Commits: [build/blueprint 3037722], [build/blueprint e5b9a15], [build/blueprint 14713a3], [build/soong b87b913],
[build/soong fbdc285].

**soong_build memory.** soong_build reached 54 GB without a memory limit. soong_ui passed half of available memory to
soong_build as `--memory_limit`. That value was part of the analysis command, so its hash changed on every run and siso
reran the full Soong analysis even without source changes. soong_build now reads available memory at startup and sets
half of it as its soft limit. The analysis command is unchanged across runs, so a build without source
changes skips the analysis. Measured on userdebug full build without source changes: Soong analysis from
8 min 54 s to 1.9 s, regular build phase from 11 min 36 s to 2 min 42 s.

Commits: [build/soong 6557b4a], [build/soong f0d9121], [build/blueprint d2a8ef5], [build/soong 91bdf0d],
[build/soong 28a06b3].

**Release-config flag reading.** release-config read 1,250 flag files two at a time. 32 readers brought it from 21
seconds to 720 ms. A wildcard BoardConfig.mk lookup dropped lunch dumpvars from 49 to 14 seconds.

Commits: [build/soong c959b27], [build/make 5bb24fe].

**File server serialization.** File lookups in one parent directory were serialized by the file server. Strided dispatch
cut the finder probe from 10 to 8 seconds and siso source stats from 3.4 to under one second.

Commits: [build/soong afa57f0], [build/siso 25c0b3d], [build/siso 4b868e5].

**Source lookups by open directory.** Before the first build step, siso looked up every source file by full path. On a
FUSE or network file system the kernel looks up every directory component of every path again on each call. The FUSE
client runs lookups in one directory in series, regardless of how many threads siso starts. siso now groups the source
files by directory and opens each directory once relative to the one above it. It calls `fstatat` for each name on the
open directory. The file system then resolves one lookup per name and one per directory, in place of one per directory
component of every path. In a build without source changes on a FUSE source share, the scheduling phase took 28.5 to
36.7 seconds over three builds before the change and 25.3 seconds in one build after it. The walk of the first target,
which contains the source check, took 14.8 to 19.5 seconds before and 11.5 seconds after.

Commits: [build/siso 9037bd8].

**Kati and Ninja generation.** Kati used one CPU and parsed 676 MB of C/C++ export lists that nothing compiled. Parallel
writes and numbered export lists shrank the Ninja file from 1,010 MB to 337 MB.

Commits: [build/kati 9419e88], [build/kati 824367c], [build/soong 6ca7aa0], [build/make 5527163], [build/soong 8780007],
[build/kati 2c86ec2], [external/xos c36e5b6].

**Kati stamp checking.** The Kati stamp check expanded 11,806 globs in series. Checking on every CPU dropped it from 24
to 6.5 seconds.

Commits: [build/kati ff722c6], [build/kati 6127cb9], [build/make b90873a].

**Kati symbol table.** Kati's symbol table spent 13% of CPU interning and 7.6% destroying diagnostic messages. An
open-addressing table cut about 12%.

Commits: [build/kati 1265c82], [build/kati c726778].

**Kati allocator overhead.** A CPU profile of the main Kati run showed about 12 % of its time in the glibc allocator.
ckati now links mimalloc. Measured on two guacamole builds with Kati evaluation forced: the main Kati run dropped from
213.3 s to 198.5 s wall time (7 % less) and evaluation from 152.8 s to 138.2 s. Peak memory rose from 19.48 GB to
19.85 GB (1.9 %). Kati runs before the build steps start, so the increase does not add to the memory peak of the build.

Commits: [external/xos 5d97bf8].

**Kati evaluation overhead.** CPU profiles of the main Kati run showed about 25 % of its time in allocation and string
growth, up to 5.5 % in a std::set lookup of variables under evaluation, 3 to 4 % in the parser, and 2 to 2.5 %
building evaluation frames even when tracing was off. A bitmap replaces the set lookup, function arguments evaluate
into reused strings, a table finds expression terminators, and evaluation frames are built only when tracing is on.
Measured on a full build with Kati evaluating against two earlier builds: wall time dropped from 207 and 213 s to
198 s, with 23 % fewer allocator samples and 14 % fewer libstdc++ samples. On a synthetic makefile with 300,000
modules user CPU dropped 16 to 19 %.

Commits: [build/kati d08b3c1], [build/kati 09eb9f0], [build/kati 3614127], [build/kati 6d267e5].

**Kati find-output ordering.** Kati regenerated the Ninja file when rewriting a file changed the order in which find
listed names, even though the set of names was unchanged. The stamp check now compares find output as a set of words.
Adding or removing a file still triggers regeneration.

**Module Ninja file partitioning.** Soong sorted all modules and wrote build actions into ten Ninja files. A rerun
rewrote the ten files, 9.4 GiB in total. Each module now goes into the Ninja file for the first two directory levels of
the Android.bp that defines it. Soong writes a file only when the content has changed, so a rerun on unchanged inputs
writes 0 files.

Commits: [build/blueprint 097cc9d], [build/blueprint 6dfddba].

**Sandboxed step reruns.** A change to sbox reran 110,000 steps because each overwrote its outputs with a new mtime.
Sandboxed rules now pass `--write-if-changed` and are marked restat.

Commits: [build/soong af86ccb].

**Jarjar class renaming.** Soong renamed classes inside jars with jarjar, a Java tool built on ASM that started a JVM
for each step. In a guacamole build, 990 of 1,007 jarjar steps had rule files with only exact class renames, such as
aconfig flag classes moved to a hidden package. A Rust tool, rename_classes, now handles those 990 steps; the 17 steps
with wildcard rules still run jarjar. Measured on 59 Settings jar shards run sequentially with files in memory: jarjar
took 67.7 CPU-seconds and 56.9 s wall time, rename_classes took 0.07 CPU-seconds and 1.2 s wall time. The
framework-minus-apex jar also stopped renaming its header jar a second time.

Commits: [build/soong 287c5a5], [build/soong d4acfa8], [build/soong 9cf4211].

**Copy and link overhead.** Copy steps ran a shell at 3.4 seconds each for a few kilobytes. siso now copies in-process.
SDK links depended on the full NDK copy set; they now reference stubs where Soong built them.

Commits: [build/soong 598e78d], [build/soong be77da2], [build/make 2738756], [build/siso 33dd0cf].

**Linker debug info.** Linking soong_build included 11 MB of DWARF in a 62 MB binary. Go programs now link with `-w`.

Commits: [build/blueprint 01670cd].

**Kernel rebuild checks.** The kernel step took over an hour with nothing to rebuild because git rehashed 78,000 files
on the network mount. `core.checkStat=minimal` brought `git status` from two minutes to three seconds. Parallel reads
cut the input check from nine to under four minutes. The git state step listed all 78,700 kernel-tree files as inputs
and ran find over the tree after each run, about 38 seconds each time. It now depends only on the four git files a
commit, checkout or tag writes, and kbuild's own depfile catches edited sources.

Commits: [build/custom f9b80b1], [build/custom 838a9f9], [build/custom cb42a29], [build/custom 94c29b5].

**Signing and packaging.** A no-change signing run still checked all 675,000 stored files. It now checks only the delta
directory and derives the date from file mtimes. The target-files intermediate used full deflate. It now uses level 0,
and the final package stays compressed. Even when every step was up to date, siso recorded the size and mtime of every
main-build file before and after signing to detect a step that changed one, about four minutes each way. It now records
them only when a signing step runs a command, dropping an unchanged signing run from about ten minutes to two and a
half.

Commits: [build/siso b13e27c], [build/siso 916a0f1], [build/soong f99b51c], [build/soong f0d9121], [build/make a17e64d],
[external/xos 26a624e], [build/siso a429673].

**API stubs after a method body edit.** Metalava builds the API stubs and signature files of every `droidstubs` module
from its sources. An edit inside a method body of a framework source reran every metalava run that reads the source,
although stubs do not contain method bodies and the outputs did not change. Metalava now reads a copy of the sources
written by `strip-method-bodies`, a Kotlin tool built on javaparser, which empties the method and constructor bodies.
The copy contains the bodies read by metalava: those of a method with a synchronized block, reported by API lint, and
of a method returning a typedef, where metalava checks the returned constants against the typedef. The tool rewrites a
copy only when its content changes. So an edit inside a body not read by metalava runs the copy rule once per stub
module and does not rerun metalava. An API edit still reruns metalava.

**Compliance database import.** `compliance_metadata_import` writes `compliance-metadata.db`, read by the NOTICE files
and the SBOM. It wrote each table unsorted into the database file, copied it sorted into a second table and let
`auto_vacuum` move the pages after dropping the first. For 277 MB of input that wrote 3.4 GB for a 330 MB database and
took 446 seconds in a full build. The importer now sorts the lines in memory, keeping only each line and its sort
values, and writes every row once: 330 MB written, with byte-identical rows.

**Gensrcs shard inputs.** Each shard of a gensrcs module had every source file of the module as an input, and sbox
copied all of them into the sandbox. In core_oj_api_files, each shard copied 1,417 files and used 50. The shard steps
ran 32 to 490 s each, 11,181 s of step time in total. A gensrcs module can now set `reads_other_srcs: false`, so sbox
copies only the files assigned to the shard and those expanded from `$(location)` or `$(locations)` in the command. The
default is `true` because commands such as protoc read imports among the sources. With the flag set on
core_oj_api_files, each of the 29 shards copied 50 files, the steps ran 70 to 145 s each, and total step time dropped
to 3,997 s.

**Installer payload verification.** `web-installer dist` verified the installer page against the signed package by
compressing every 2 MiB chunk of about 2.9 GB of partition images with xz and bzip2, using the shorter result, in
one loop on one thread. The step now compresses chunks on as many worker threads as the machine has CPUs, and writes
results in chunk order so the output bytes are unchanged. Measured on 32 CPUs with the same inputs: wall time dropped
from 16 min 45 s to 4 min 1 s. Peak memory rose from 41 MB to 1.2 GB because each worker runs encoders on one chunk.

[build/siso a1fb7a7]: https://git.halogenos.org/halogenOS/android_build_siso/commit/a1fb7a71a0a58f06ed6a7c318d94d4152e44cf75
[build/soong 1e8564b]: https://git.halogenos.org/halogenOS/android_build_soong/commit/1e8564b827655ead2cc11ff2aac55d76da251c35
[build/soong 3fced42]: https://git.halogenos.org/halogenOS/android_build_soong/commit/3fced42ccd8d3bd439d40e9f803cae4a8fd01c97
[external/xos fd1c512]: https://git.halogenos.org/halogenOS/android_external_xos/commit/fd1c51247183fca588dbc07a39301aef99d589e2
[external/xos f428e88]: https://git.halogenos.org/halogenOS/android_external_xos/commit/f428e88ac49a19c36bca32810e2631d9fd375de8
[build/siso 607980c]: https://git.halogenos.org/halogenOS/android_build_siso/commit/607980ce4481b4f287f6935cdd31bda7b097b884
[build/siso e53b2fc]: https://git.halogenos.org/halogenOS/android_build_siso/commit/e53b2fc8ccde08ba8fbe423ec51823a4e74e52d6
[build/siso 0275dfb]: https://git.halogenos.org/halogenOS/android_build_siso/commit/0275dfbecf48428d617a51ff9bbc1604689b5cf0
[build/soong e268a42]: https://git.halogenos.org/halogenOS/android_build_soong/commit/e268a42cffa6e795d421b33b1dbafaa8f3c66e9c
[build/blueprint b753706]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/b7537065e6d20acb95fb3af7e37bb5914f11ca38
[build/blueprint 6aec609]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/6aec609f7501415c465f599c303a54375c8d79f5
[build/siso aa17e0f]: https://git.halogenos.org/halogenOS/android_build_siso/commit/aa17e0f3c70141bfe8d508932f2b8fb1308fcf69
[build/siso f3573a1]: https://git.halogenos.org/halogenOS/android_build_siso/commit/f3573a139d977ad1cd9c8b7454fd14d40ccffd0b
[build/siso e1f5bf6]: https://git.halogenos.org/halogenOS/android_build_siso/commit/e1f5bf613caa767b2a1d1f55a28d95cfaa756900
[build/siso 908251d]: https://git.halogenos.org/halogenOS/android_build_siso/commit/908251d139332b39bbcbab9adc857e5a64f069f5
[build/siso 709ab3a]: https://git.halogenos.org/halogenOS/android_build_siso/commit/709ab3adebe2d6f24c490101fbb73be0fab33209
[build/siso 6ef85ea]: https://git.halogenos.org/halogenOS/android_build_siso/commit/6ef85eae264cb0844664a9eb78f0f09fa8c16a62
[build/siso 2f88ed2]: https://git.halogenos.org/halogenOS/android_build_siso/commit/2f88ed20158fe5cc889b7450b982a80154e9d974
[build/siso 9ef8d29]: https://git.halogenos.org/halogenOS/android_build_siso/commit/9ef8d2916518315bc20fee2f34cc9fadd8720929
[build/siso bc1f989]: https://git.halogenos.org/halogenOS/android_build_siso/commit/bc1f9892520a20b6ae8247ba10a4ee4f252da6fd
[build/siso 0d6987d]: https://git.halogenos.org/halogenOS/android_build_siso/commit/0d6987d6e3f7d3acc378d1415c1b69cac1e8a4af
[build/siso 2777eb8]: https://git.halogenos.org/halogenOS/android_build_siso/commit/2777eb8fe31b6a40361ac698022eeb7ebd41c9e3
[build/siso ca3201c]: https://git.halogenos.org/halogenOS/android_build_siso/commit/ca3201c6c4cbc9cdb4cff4486443be70b922839b
[build/siso bc83110]: https://git.halogenos.org/halogenOS/android_build_siso/commit/bc8311038b95b53c890878abbccaaaa01a53765d
[build/siso 3382840]: https://git.halogenos.org/halogenOS/android_build_siso/commit/3382840925a7b9afa173e64494fb641aa020e391
[build/siso aaba837]: https://git.halogenos.org/halogenOS/android_build_siso/commit/aaba83766233aecbd024d130713368e909da8f40
[build/soong ea38e5e]: https://git.halogenos.org/halogenOS/android_build_soong/commit/ea38e5ee74cf5f71ee799a2b641a79a5c682d32e
[build/soong f0d9121]: https://git.halogenos.org/halogenOS/android_build_soong/commit/f0d9121a0fb4ac9f4095db0645d30c82a50bfb82
[external/xos 3cbf1d3]: https://git.halogenos.org/halogenOS/android_external_xos/commit/3cbf1d38d4710a7aefe9d7f444b86563dfb15deb
[build/blueprint 3037722]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/3037722c859477af9b931690f8e9a20f71e952cb
[build/blueprint e5b9a15]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/e5b9a150ca5ff2585fc959831a75b34b90072482
[build/blueprint 14713a3]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/14713a37c7b2714fac8999f7501b0459c42f06d3
[build/soong b87b913]: https://git.halogenos.org/halogenOS/android_build_soong/commit/b87b9139fe499c40016f30758535f34cfa6fe267
[build/soong fbdc285]: https://git.halogenos.org/halogenOS/android_build_soong/commit/fbdc2857ed8e2d04c434604703be980fbcc4142a
[build/soong 6557b4a]: https://git.halogenos.org/halogenOS/android_build_soong/commit/6557b4a786508c92bd1ce534a287f52dfb637280
[build/blueprint d2a8ef5]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/d2a8ef544cdcb7b4322b3bc00717897c6531fe19
[build/soong 91bdf0d]: https://git.halogenos.org/halogenOS/android_build_soong/commit/91bdf0df75be0dad3cdf3a794f7d3b93b078304e
[build/soong 28a06b3]: https://git.halogenos.org/halogenOS/android_build_soong/commit/28a06b3c15532a2b7a553d167f06d1e9261eceef
[build/soong c959b27]: https://git.halogenos.org/halogenOS/android_build_soong/commit/c959b27749111bb97cbf7449857e8a0b1fd67f16
[build/make 5bb24fe]: https://git.halogenos.org/halogenOS/android_build_make/commit/5bb24fe76981d43071996643d8a261a5697b4b3a
[build/soong afa57f0]: https://git.halogenos.org/halogenOS/android_build_soong/commit/afa57f078001fb1124e21a724f184e9f1745a07d
[build/siso 25c0b3d]: https://git.halogenos.org/halogenOS/android_build_siso/commit/25c0b3d9c42e336e64bd29f9f38b19f3b61e8e1a
[build/siso 4b868e5]: https://git.halogenos.org/halogenOS/android_build_siso/commit/4b868e5363a003e6bbdad8d26ab8c45e6b9f2b8c
[build/siso 9037bd8]: https://git.halogenos.org/halogenOS/android_build_siso/commit/9037bd89b758a3d63e68b0da2dfe3e9885fd578a
[build/kati 9419e88]: https://git.halogenos.org/halogenOS/android_build_kati/commit/9419e8888e450be28d1c8ec5dc1573df54a2a75c
[build/kati 824367c]: https://git.halogenos.org/halogenOS/android_build_kati/commit/824367c47e190d62dccf8460bd3a5c268d929c55
[build/soong 6ca7aa0]: https://git.halogenos.org/halogenOS/android_build_soong/commit/6ca7aa0aee09f25299442ae7ba2e54d0093deb01
[build/make 5527163]: https://git.halogenos.org/halogenOS/android_build_make/commit/5527163eb1a12e525005dd2008b4c7260c7c168f
[build/soong 8780007]: https://git.halogenos.org/halogenOS/android_build_soong/commit/878000768cca40845fdae7e065050662b0ea7e7c
[build/kati 2c86ec2]: https://git.halogenos.org/halogenOS/android_build_kati/commit/2c86ec24fb70f0bf8d21ab9705202b3a4ac4d2a8
[external/xos c36e5b6]: https://git.halogenos.org/halogenOS/android_external_xos/commit/c36e5b63fe5aeed930e11faefa40ff4d586d3585
[build/kati ff722c6]: https://git.halogenos.org/halogenOS/android_build_kati/commit/ff722c6df1d08edc230f0f3a9dd9cca9424f57da
[build/kati 6127cb9]: https://git.halogenos.org/halogenOS/android_build_kati/commit/6127cb980caaabe3ecb066a9a3381489c26b1705
[build/make b90873a]: https://git.halogenos.org/halogenOS/android_build_make/commit/b90873a5670642e9446137d45d6dce3127dbc231
[build/kati 1265c82]: https://git.halogenos.org/halogenOS/android_build_kati/commit/1265c82b91fc1ea48d5a9bc17b3ef449a0699b0c
[build/kati c726778]: https://git.halogenos.org/halogenOS/android_build_kati/commit/c726778220f0b548c653b7148fd895af8a829ab6
[build/kati d08b3c1]: https://git.halogenos.org/halogenOS/android_build_kati/commit/d08b3c17092cc847bdb1beaa6ba8a7d75dd92492
[build/kati 09eb9f0]: https://git.halogenos.org/halogenOS/android_build_kati/commit/09eb9f0ee075985ceefeae8ce6051bd3196fc94b
[build/kati 3614127]: https://git.halogenos.org/halogenOS/android_build_kati/commit/361412781c30efe6ad59e34113bdbd2caf524b24
[build/kati 6d267e5]: https://git.halogenos.org/halogenOS/android_build_kati/commit/6d267e55d86ef3700d7fd2256c72b6103eebb58d
[build/soong af86ccb]: https://git.halogenos.org/halogenOS/android_build_soong/commit/af86ccbdf6ce54a05be685eb44c4358d3f423e47
[build/soong 598e78d]: https://git.halogenos.org/halogenOS/android_build_soong/commit/598e78db7700133b61e15d7ced3cc40d07231a3e
[build/soong be77da2]: https://git.halogenos.org/halogenOS/android_build_soong/commit/be77da27c4a5c23d6be1dc6af044f38e72790589
[build/make 2738756]: https://git.halogenos.org/halogenOS/android_build_make/commit/27387565fccd38d29d95c7cbd18a3725e22b24a7
[build/siso 33dd0cf]: https://git.halogenos.org/halogenOS/android_build_siso/commit/33dd0cff22b8bb6937bb9618bb698447c7439c5f
[build/blueprint 01670cd]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/01670cd298d7fd4fe42ccddc28faa03affb8c1ec
[build/blueprint 097cc9d]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/097cc9dee5e176517aa9fec1739fd20737d1e6eb
[build/blueprint 6dfddba]: https://git.halogenos.org/halogenOS/android_build_blueprint/commit/6dfddba2c35ca6459a29db31a6c459c80df27054
[build/custom f9b80b1]: https://git.halogenos.org/halogenOS/android_build_custom/commit/f9b80b1e5465fe7776423018a33dcac49d50a0d5
[build/custom 838a9f9]: https://git.halogenos.org/halogenOS/android_build_custom/commit/838a9f9b0a3d4ffad53e65961efcfbc726139234
[build/custom cb42a29]: https://git.halogenos.org/halogenOS/android_build_custom/commit/cb42a29da493dd9b61b7627ec9a657f351b53cd2
[build/custom 94c29b5]: https://git.halogenos.org/halogenOS/android_build_custom/commit/94c29b52c6ba8ade4406fe044a08b3ae4adc2579
[build/siso b13e27c]: https://git.halogenos.org/halogenOS/android_build_siso/commit/b13e27c530b3d4776487f8b8f9f3920950677051
[build/siso 916a0f1]: https://git.halogenos.org/halogenOS/android_build_siso/commit/916a0f1cc85d1f57183cd5e1f36bf785a96f9a03
[build/soong f99b51c]: https://git.halogenos.org/halogenOS/android_build_soong/commit/f99b51c453b203e61a0dd115be99acf61c62c2db
[build/make a17e64d]: https://git.halogenos.org/halogenOS/android_build_make/commit/a17e64d254793f3bcdb45084af7b49535fa838a3
[external/xos 26a624e]: https://git.halogenos.org/halogenOS/android_external_xos/commit/26a624ecc075ea545b6852b71cd100ea36cdabcd
[build/siso a429673]: https://git.halogenos.org/halogenOS/android_build_siso/commit/a429673577e72d760709cc5a40031121524f8b61
[build/soong 287c5a5]: https://git.halogenos.org/halogenOS/android_build_soong/commit/287c5a53555bb633720f066a20f9b0251d4431f1
[build/soong d4acfa8]: https://git.halogenos.org/halogenOS/android_build_soong/commit/d4acfa8082a94d274a02ee2ea48d80bfc7e8f1d5
[build/soong 9cf4211]: https://git.halogenos.org/halogenOS/android_build_soong/commit/9cf421101da582859eba653b85911e6eab1d10eb
[external/xos 5d97bf8]: https://git.halogenos.org/halogenOS/android_external_xos/commit/5d97bf80313991232443ca040d70ec71a2ff64b1
