<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ClayGendron/wasi-perl/main/docs/assets/wasi-perl-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ClayGendron/wasi-perl/main/docs/assets/wasi-perl-light.svg">
    <img alt="WASI-PERL" width="512" src="https://raw.githubusercontent.com/ClayGendron/wasi-perl/main/docs/assets/wasi-perl.svg">
  </picture>
</p>

<p align="center">
  <a href="https://pypi.org/project/wasi-perl/"><img alt="PyPI" src="https://img.shields.io/pypi/v/wasi-perl"></a>
  <img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-3776AB">
  <a href="https://github.com/ClayGendron/wasi-perl/actions/workflows/release.yml"><img alt="Release" src="https://github.com/ClayGendron/wasi-perl/actions/workflows/release.yml/badge.svg"></a>
  <a href="https://github.com/ClayGendron/wasi-perl/blob/main/LICENSE"><img alt="Licence" src="https://img.shields.io/github/license/ClayGendron/wasi-perl"></a>
  <img alt="Perl 5.42.3" src="https://img.shields.io/badge/Perl-5.42.3-39457E">
  <img alt="wasm32-wasip1" src="https://img.shields.io/badge/target-wasm32--wasip1-654FF0">
</p>

**A secure Perl 5 sandbox for agent-generated code.**

```
pip install wasi-perl
```

wasi-perl is Perl 5.42 compiled to WebAssembly (`wasm32-wasip1`) as one static binary, with the core XS modules linked in and the pure-Perl core library beside it. It is built to run the Perl that AI agents write, above all `perl -ne`, `-pi -e`, `-lane` and `-0777` one-liners over files, kept apart from the host. By default the sandbox sees no host files, cannot write anything and has no network.

Run it from Python, from the command line, or load the same `perl.wasm` into any WebAssembly host that supports exception handling and SIMD128.

- **Safe by default.** No host folder, no network and nothing writable unless you grant it. Every call has a deadline, a memory cap and an output cap. `fork`, `exec`, `system`, backticks, pipe opens and signal handlers die with "… is not available in the wasi-perl sandbox", which `eval` can catch.
- **Native behaviour.** Every release runs a set of agent-style one-liners compared byte for byte with native perl 5.42.3 (two differ on Windows, as its filesystem does) and sandbox escape tests on Linux (x86-64 and arm64), macOS (arm64) and Windows (x86-64), and Perl's own `t/` suite on Linux.
- **Fast JSON and CSV.** Cpanel::JSON::XS and Text::CSV_XS are compiled in, behind `JSON::MaybeXS` and `Text::CSV`. [Fast Perl](https://github.com/ClayGendron/wasi-perl/blob/main/docs/fast-perl.md) says which forms of common programs cost several times fewer instructions.
- **Files from your own code.** A mount serves the sandboxed program's files from a Python object of yours instead of a host folder.
- **Modules loaded ahead of time.** A preload image you make at install time starts each call with its modules already compiled.
- **A sibling of [wasi-python](https://github.com/ClayGendron/wasi-python).** Mounts and preload images use wasi-python's API, name for name.

# Installation and quick start

```
$ pip install wasi-perl
$ wasi-perl run -- -e 'print "hello, WebAssembly\n"'
{"exit_code": 0, "fuel_used": null, "stderr": "", "stdout": "hello, WebAssembly\n", "trapped": null, "truncated": []}
```

Requires Python 3.11 or later and installs `wasmtime` (`>=51,<52`). The wheel carries `perl.wasm` and its library, so nothing else is downloaded. The first call compiles `perl.wasm` and caches the compiled module; [The module cache](#the-module-cache) says where, and what to keep it apart from.

# Documentation

- [Modules](https://github.com/ClayGendron/wasi-perl/blob/main/docs/modules.md): what is linked in, what comes from CPAN, what is left out and why, and how to add Perl code of your own.
- [The sandbox](https://github.com/ClayGendron/wasi-perl/blob/main/docs/sandbox.md): what a sandboxed program cannot do, what still works, and what differs from native Perl.
- [Fast Perl](https://github.com/ClayGendron/wasi-perl/blob/main/docs/fast-perl.md): the fast way to write common programs in the sandbox, with each speed-up measured, and why `File::Find` needs a `cwd`.
- [Mounts](https://github.com/ClayGendron/wasi-perl/blob/main/docs/mounts.md): serving the sandboxed program's files from your own code.
- [Preload images](https://github.com/ClayGendron/wasi-perl/blob/main/docs/snapshots.md): starting calls with their modules loaded, and keeping an image private.
- [Changelog](https://github.com/ClayGendron/wasi-perl/blob/main/CHANGELOG.md) and [security policy](https://github.com/ClayGendron/wasi-perl/blob/main/SECURITY.md).

# From Python

```python
from wasi_perl import run

done = run(["-e", 'print join(",", map { $_ * 2 } 1..5), "\n"'])
print(done.exit_code, done.stdout.decode())
```

```
0 2,4,6,8,10
```

`run` returns a `Completed` with `exit_code`, `stdout`, `stderr` (bytes), `trapped` (`None`, `"deadline"`, `"out of fuel"`, `"out of file calls"`, or wasmtime's words for another trap), `fuel_used`, `truncated`, `files`, the record of a call with mounts, and `image_sha256`, the image a call from a preload image started from. An uncaught `die` is exit code 255, as in native Perl. Nothing the program does makes `run` raise.

# Grants

The program inside the sandbox is the guest; your program is the host. The guest sees a host folder only through a `Grant`, read-only unless it says `writable=True`.

```python
from pathlib import Path

from wasi_perl import Grant, run

Path("shared").mkdir(exist_ok=True)
Path("shared/hello.txt").write_text("hello from shared\n")
Path("private").mkdir(exist_ok=True)
Path("private/secret.txt").write_text("secret\n")

code = r"""
for my $path ("/shared/hello.txt", "/private/secret.txt", "/shared/../private/secret.txt") {
    if (open(my $f, "<", $path)) { print "$path -> ", scalar <$f> }
    else { print "$path -> $!\n" }
}
open(my $out, ">", "/shared/new.txt") or print "write to /shared -> $!\n";
"""

done = run(["-e", code], grants=[Grant("shared", "/shared")])
print(done.stdout.decode())
```

```
/shared/hello.txt -> hello from shared
/private/secret.txt -> No such file or directory
/shared/../private/secret.txt -> Operation not permitted
write to /shared -> Operation not permitted
```

A one-liner edits files in place only in a writable grant, and `cwd` sets the working folder:

```python
run(
    ["-pi", "-e", "s/colour/color/g", "notes.txt"],
    grants=[Grant("docs", "/docs", writable=True)],
    cwd="/docs",
)
```

What the guest always sees, read-only: the Perl library at `/usr/local/lib/perl5` and an empty `/dev/null`. There is no `/`, no `/tmp` and no `HOME` unless you grant them. The guest's environment is exactly `env=` (plus `PWD` from `cwd=`); nothing of your own environment reaches it.

A grant is refused before the guest runs when its guest path is not absolute and normalized, is `/`, or is at, under or above `/usr/local/lib/perl5` or `/dev`; when two grants share a guest path; when a read-only grant lies inside a writable one; when any grant reaches a module cache; when a writable grant reaches the artifact set, this package or wasmtime; and when a symbolic link on the way lies in a folder you can write.

# Mounts

A `Mount` serves the guest's files from your own Python code instead of a host folder: rows in a database, an object store, or a permission layer of your own. Your provider answers `stat`, `list` and `read` on normalized paths, and, for a writable mount, `write`, `mkdir`, `remove`, `rmdir` and `rename`. Every provider call is counted in `done.files` and bounded by `max_file_calls`. The API is [wasi-python](https://github.com/ClayGendron/wasi-python)'s, name for name. [docs/mounts.md](https://github.com/ClayGendron/wasi-perl/blob/main/docs/mounts.md) shows a provider, what each Perl operation costs it, and the limits.

# Preload images

A *preload image* is the guest's memory after your code ran once. `make_package_snapshot()` loads eight core modules once, and each call given `snapshot=` that image starts with them compiled: a call that loads them runs several times faster, on Linux. You make the image yourself, at install time; wasi-perl ships none. The API is wasi-python's. [docs/snapshots.md](https://github.com/ClayGendron/wasi-perl/blob/main/docs/snapshots.md) says what an image keeps, what each call gets afresh, and how to keep its hash seed private.

# Limits

Every call runs under limits; a call that names none has the defaults: 1 GiB of memory, 60 s, and 16 MiB of output per stream. `defaults()` and `set_defaults()` read and replace them.

Each open handle holds a 64 KiB buffer once it is read or written, so a program that keeps many handles open needs more memory: 250 of them take about 16 MiB. A call stopped by a limit keeps only the output the program had flushed; `docs/sandbox.md` says how much can be lost.

```python
from wasi_perl import run

spin = ["-e", "1 while 1"]
print(run(spin, deadline_s=1).trapped)
print(run(spin, fuel=10_000_000).trapped)
print(run(["-e", 'print "x" x 10_000_000'], output_bytes=1_000_000).truncated)
done = run(["-e", 'my $n = 512 << 20; my $x = "x" x $n'], memory_bytes=128 << 20)
print(done.exit_code, done.stderr)
```

```
deadline
out of fuel
('stdout',)
1 b'Out of memory in perl:util:safesysrealloc\n'
```

# From any language

`wasi-perl run [OPTIONS] [--] ARG...` (also `python -m wasi_perl run`) prints one JSON line with sorted keys `exit_code`, `fuel_used`, `stderr`, `stdout`, `trapped` and `truncated`. Output that is not valid UTF-8 comes as `stdout_base64` or `stderr_base64` instead. Each option is one of `run`'s arguments: `--grant GUEST=HOST`, `--grant-writable GUEST=HOST`, `--cwd GUEST`, `--env KEY=VALUE` (or `--env KEY` to pass your own value), `--stdin PATH|-`, `--deadline-s`, `--memory-bytes`, `--output-bytes`, `--fuel` (each takes `none`), `--cache-dir PATH` and `--no-cache`.

```
$ wasi-perl run --grant /logs=./logs -- -ne 'print if /ERROR/' /logs/app.log
```

The command exits 0 when the call returned (the JSON says how the program ended), 1 when `run` refused it (one JSON line with `error` and `kind`), 2 for a usage error and 130 for Ctrl-C, which stops a computing guest at once. From Python, Ctrl-C during `run` on the main thread stops the guest and raises `KeyboardInterrupt`.

# The module cache

The first call compiles `perl.wasm` and keeps the compiled module in a cache folder of your own (`~/.cache/wasi_perl` on Linux, `~/Library/Caches/wasi_perl` on macOS, `%LOCALAPPDATA%\wasi_perl\cache` on Windows, or `$WASI_PERL_CACHE`). Never point `cache_dir` or `$WASI_PERL_CACHE` at a folder you grant to a guest, in any process: a compiled module is native code. Within one process the runner refuses to use a cache at, inside or above any folder it has granted writable. A module loaded from the cache is copied into memory, so nothing done to the cache's file afterwards reaches it: on Linux into a sealed memory file that wasmtime maps.

Installed by uv, whose default on Linux and Windows links each file from its cache by hard link, wasmtime's native library has a second name in uv's cache. A writable grant that holds such a second name is refused, and a writable grant too large to search (100,000 entries) is refused while one exists. Install with `UV_LINK_MODE=copy` to have no second names.

# Not protected

- Symbolic links a guest leaves in a writable grant. The guest cannot follow one out of the grant, but your own program, reading the folder afterwards, can.
- A host folder swapped by another writer between the runner's check and wasmtime's own open of it. Within one process the runner keeps a registry of the grants of the calls running now, and refuses a grant at, inside or above another live call's writable grant (and a writable grant over another live call's grant), so no guest of this process can do it; another process, or another guest of another process, with write access to a folder on the way still could.
- Host descriptors. The runner raises the process's soft open-file limit toward its hard limit once, then counts each running call as 256 descriptors, the most the guest's own descriptor table holds. A call alone is never refused; a call beside others past half the soft limit (4,096 on Windows) raises `TooManyCalls` before it starts.
- On Windows, the module cache is trusted by its kind (a folder, a file with one name, no link) and the folder's access list, not by its owner: keep `cache_dir` in a folder only you can write, as `%LOCALAPPDATA%` is.
- A mount made over one of the runtime's own files while a process runs. The runner keeps its scan of the runtime's files while their folders are unchanged, and a mount over a file changes no folder. Making one needs mount privilege, which can replace any runtime file anyway.
- `SHA256SUMS` proves the set is whole, not who made it, and the library is hashed once per process: a library file changed while a process runs is seen by the next process.
- Disk use inside a writable grant, and anything a writable grant holds that a later call reads.
- Timing, the real clock and entropy.

# Licence

The project's code is Apache-2.0. Perl is under the Artistic License or GPL-1.0-or-later; its notice ships inside the wheel. Cpanel::JSON::XS, Text::CSV_XS, JSON::MaybeXS, Text::CSV and Algorithm::Diff are under Perl's own terms.
