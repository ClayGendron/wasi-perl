# Changelog

## Unreleased

## 0.1.0 — 2026-12-05

The first release of wasi-perl: Perl 5.42.3 compiled to WebAssembly, to run the Perl that AI agents write kept apart from the host. One pinned set: Perl 5.42.3, built with wasi-sdk 34 for `wasm32-wasip1` and optimised with binaryen `version_133`, run with wasmtime 51.

```
pip install wasi-perl
```

### Highlights

- **Safe by default.** No host folder, no network and nothing writable unless granted. Every call has a deadline, a memory cap and an output cap. `fork`, `exec`, `system`, backticks and signal handlers die with a clear message that `eval` can catch.
- **Agent one-liners behave as native perl.** 226 `-ne`, `-pi -e`, `-lane`, `-0777` and other one-liners match native perl 5.42.3 byte for byte on Linux, macOS and Windows (two differ on Windows, as its filesystem does), and Perl's own `t/` suite runs on Linux with 0 failures (439 files pass; the 177 that need processes, signals and the like are excluded, each with its reason).
- **Fast JSON and CSV.** Cpanel::JSON::XS and Text::CSV_XS are compiled in. On one Linux VM a 1.4 MB JSON file decodes in about 45 ms, against 1,250 ms with JSON::PP.
- **Mounts.** Serve the guest's files from your own Python code, such as a database, an object store or a permission layer, instead of a host folder.
- **Preload images.** Load common modules once, at install time, and start each call with them compiled: `use strict; use warnings; use POSIX; use JSON::PP; use List::Util` in about 5 ms instead of 23 ms, on one Linux VM.
- **From Python, the command line, or any WebAssembly host.** `run()` returns how the program ended and never raises for anything the program does; `wasi-perl run` prints a call's result as one JSON line; `perl.wasm` runs in any host with exception handling and SIMD128.

### The runtime

- `perl.wasm`: Perl 5.42.3 as one static WebAssembly module. It imports only `wasi_snapshot_preview1` and needs a host with exception handling (`die` and `eval` unwind through WebAssembly exceptions, not Asyncify) and SIMD128. It is built from pinned sources with a hand-written `config.sh`, a host miniperl and no patch to Perl, then run once through binaryen's `wasm-opt -O3`, which makes it 8.1% smaller and 2.0–3.4% cheaper to run on every workload measured. The pass is deterministic: the build runs it again and gets the shipped bytes.
- `perl-reactor.wasm`: the same Perl linked a second time as a WASI reactor, from which preload images start. It holds no image and no seed.
- The core XS modules are linked in statically, among them POSIX, List::Util, Scalar::Util, Data::Dumper, Storable, Encode and its tables, Digest::MD5, Digest::SHA, MIME::Base64, Time::HiRes, Cwd, File::Glob, IO, Fcntl, Socket, Compress::Raw::Zlib and ::Bzip2, Unicode::Normalize, Unicode::Collate, Time::Piece, B and Opcode. JSON::PP, File::Spec and the rest of the pure-Perl core library ship as one read-only folder. [Modules](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/modules.md) lists what is left out and why: threads, IPC::SysV, Sys::Syslog, the DB_File family and PerlIO::mmap.
- Five modules from CPAN, each built unchanged from a tarball pinned by URL and SHA-256, all under Perl's own terms. Cpanel::JSON::XS 4.83 and Text::CSV_XS 1.65 are linked in; JSON::MaybeXS 1.004008, Text::CSV 2.06 and Algorithm::Diff 1.201 are in the library. `use JSON::MaybeXS` picks Cpanel::JSON::XS, and `use Text::CSV` picks Text::CSV_XS. Decoding a 1.4 MB JSON file takes 370 M guest instructions, against JSON::PP's 11,156 M, and parsing 50,000 quoted CSV rows 1,511 M, against Text::ParseWords' 18,215 M. One output differs from JSON::PP: a float with a whole value encodes as `5.0`, not `5`.
- Processes and signals are refused, clearly. `fork`, `exec`, `system`, backticks, pipe opens, `pipe`, `wait`, `waitpid`, `kill`, `alarm`, `dump` and a `%SIG` handler each die with "… is not available in the wasi-perl sandbox", which `eval` can catch. `$SIG{__WARN__}` and `$SIG{__DIE__}` work. Core modules that set a handler while they load, such as Math::Complex, still load.
- Perl's seeds come from the host's randomness. The guest serves `/dev/urandom` and `/dev/random` itself, from WASI's `random_get`, so Perl's hash order, its internal random state and `srand` cannot be guessed from the time a call started. The host never sees the name. Calls from one preload image share that image's seed (below).
- Module loading asks the host only about library files that may exist. `perl.wasm` holds an index of its library's 1,728 files and folders and answers "no such file" itself for any other path under `/usr/local/lib/perl5`, so `use strict; use warnings; use POSIX; use JSON::PP; use List::Util` makes no failed host lookups. The library must be mounted read-only, as the runner mounts it; to add Perl code, grant it in its own folder and name that with `-I` or `PERL5LIB`.
- Files are read and written 64 KiB at a time, and `memchr`, which Perl calls for each line it reads, compares sixteen bytes a step. On one Linux VM, a grep over a 10 MB log takes 61 ms and `-pi` over it 122 ms.
- Exit statuses match native Perl on Linux. An uncaught `die` exits 255. An exit taken from `$!` uses Linux's errno numbers. Statuses are masked to 0–255. wasmtime 51 refuses statuses of 126 and above, so the module exports `wasi_perl_exit_status` for the host to read them.
- Descriptors behave as on POSIX. The guest's own table gives `dup`, `dup2`, `F_DUPFD`, `>&STDOUT` and the `&=` forms, numbered lowest-free, so Test::More works. Four-argument `select` reads Perl's bit vectors.
- In-place editing works on every host, Windows included: when the host refuses to rename over a file the guest holds open, the guest releases its own handles on it and retries.
- Special files are refused at open (`ENXIO`), so a FIFO in a grant cannot hold the host. Every clock wait is cut into 10 ms slices, so a sleeping guest keeps its deadline.

### The Python package

- `run(argv, *, grants, mounts, env, stdin, snapshot, cwd, fuel, deadline_s, memory_bytes, output_bytes, cache_dir, artifacts, max_file_calls)` returns `Completed(exit_code, stdout, stderr, trapped, fuel_used, truncated, files, image_sha256)`. `wasi-perl run [OPTIONS] -- ARG...` runs one call and prints its exit code, output, trap, fuel and truncated streams as one JSON line; mounts and preload images are for Python callers.
- Safe by default. No host folder, no network and nothing writable unless granted. Every call has a deadline (60 s), a memory cap (1 GiB) and an output cap per stream (16 MiB). The guest's environment is only what the caller passes.
- Grants are checked before any work. Guest paths are normalised. A grant may not overlap the runtime's own library, a module cache, this package, wasmtime or the host Python's folders. Within one process, a call's grants may not overlap another live call's writable grants.
- Mounts: `run(argv, mounts=[Mount(provider, "/work")])` serves the guest's files from your own code, read-only unless `writable=True`. Every provider call is counted in `Completed.files` and bounded by `max_file_calls` (10,000 by default). A mount writes no host file. The API is [wasi-python](https://github.com/ClayGendron/wasi-python)'s, name for name, so a provider written for one works with the other. [Mounts](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/mounts.md) says what each Perl operation costs a provider.
- Preload images: `make_package_snapshot()` loads `strict`, `warnings`, `POSIX`, `List::Util`, `JSON::PP`, `Data::Dumper`, `Storable` and `Encode` once, and a call given `run(..., snapshot=image)` starts with them compiled; `make_snapshot(code)` keeps what any code of yours left. A bare `-e 1` costs about 0.7 ms more from an image, so pass one only to calls that load modules. wasi-perl ships no image: each image draws its own hash seed, which every call from it shares, so keep the image, its saved file and the module cache, which holds the image's compiled form, as private as a key, and make one only from your own code. A call whose `env` names a variable Perl reads only as it starts, such as `PERL_HASH_SEED` or a locale variable, runs `perl.wasm` instead of the image, with `image_sha256` set to `None`. [Preload images](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/snapshots.md) says what an image keeps and what each call gets afresh.
- Small fixed cost. On one Linux VM a warm call costs 1.4–1.8 ms on the host, and a call with a writable grant about 2.7 ms.
- The compiled module is cached as wasi-python caches it. The folder must be 0700 and owned by the user, files are 0600, and a module is loaded through the descriptor that was checked and compiled from bytes hashed once; on Linux it is copied into a sealed memory file that wasmtime maps. A folder any call of the process granted writable is never used as a cache.
- The artifact set is checked against its `SHA256SUMS` before use.

### Documentation

- [Fast Perl](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/fast-perl.md): the fast way to write common programs in the sandbox, each speed-up a measured ratio of guest instructions. `-0777` for whole-file regex work, a Schwartzian transform for keyed sorts, the compiled-in JSON and CSV parsers, and `use POSIX ()`.
- [The sandbox](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/sandbox.md): what is refused, what still works, and what differs from native Perl.
- [Modules](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/modules.md), [Mounts](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/mounts.md) and [Preload images](https://github.com/ClayGendron/wasi-perl/blob/v0.1.0/docs/snapshots.md).

### Judged by

- Perl's own `t/` suite, run one file per guest: 616 files, 439 pass and 0 fail; the other 177 are listed in `tests/perl_t/exclusions.toml`, each with its reason (143 start a child process, 11 need signals, 2 are refused calls, 6 check Perl's own source tree, 6 are WASI differences, 6 are for other systems, 3 are known bugs), a failure signature and a floor of passing results that may not fall (19,052 in all).
- 226 agent-style one-liners (`-ne`, `-pi -e`, `-lane`, `-F`, `-0777`, `-00`, modules, errors, Unicode, paths), byte for byte against native perl 5.42.3, on Linux x86-64 and arm64, macOS arm64 and Windows x86-64. Two cases differ on a Windows host, each allowed with its reason: NTFS gives a directory a size of 0, and writing to a directory there fails with EINVAL, not EISDIR.
- wasi-python's sandbox escape tests, ported to Perl: reads outside a grant, `../` and absolute climbs, links made by the host or the guest, every kind of write to a read-only grant, FIFOs, a guest that sleeps forever, and planted code; and the same for mounts.

Every time, size and instruction count in these notes comes from a measurement memo under [`context/research/`](https://github.com/ClayGendron/wasi-perl/tree/v0.1.0/context/research), with the command that produced it.

### Known issue

- Under Python 3.11, and probably 3.12, a `run()` still writing the guest's output on a daemon thread when the interpreter shuts down can abort the process at exit. Let calls finish, or join their threads, before the process exits.

### Verify a download

Every asset of this release carries a build provenance attestation from the release workflow: `gh attestation verify perl.wasm --repo ClayGendron/wasi-perl --signer-workflow ClayGendron/wasi-perl/.github/workflows/release.yml`.
