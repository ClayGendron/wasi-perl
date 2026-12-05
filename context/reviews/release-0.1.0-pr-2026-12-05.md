# Review: the 0.1.0 release (PR #34)

Reviewer: a fresh agent (Claude Opus 5.5, `claude-opus-5-5`) that did not write the change. 2026-12-05.

- **Reviewed:** `git diff origin/dev..release/0.1.0`, two commits, `c44ca14` and `358c75e` (head `358c75ed5f2b992202f0a9f1c323fa88ba7e7add`), base `origin/dev` at `29b3db8`. Nine files: `CHANGELOG.md`, `README.md`, `SECURITY.md`, `pyproject.toml`, three SVGs under `docs/assets/`, and a memo with its script under `context/research/`.
- **Read against:** `AGENTS.md`, `context/constitution.md`, `context/roadmap.md`, the old wording (`git show origin/dev:CHANGELOG.md`, `git show origin/dev:README.md`), `src/wasi_perl/`, `docs/`, the memos the old entries cite, `tests/`, `.github/workflows/ci.yml` and `release.yml`, wasi-python's `SECURITY.md` (through `gh api`), and the wasmtime advisory GHSA-f2pq-268w-886c (through `gh api`).
- **Where:** the checkout at `/Users/claygendron/Git/Repos/wasi-perl`, unchanged apart from this file. Scratch output went to the session's scratch folder. There is no `build/` here, so the guest checks skip (see Runs).

Labels: EXECUTED means I ran it and saw the result. READ means I read it in a file or a log. INFERRED means my reasoning.

## Verdict

**Does not land, round 1.** The release mechanics are sound. The notes extract whole with `release.yml`'s awk. `pyproject.toml` is valid. Every link target exists on this branch. The README renders on PyPI with its banner, badges and in-page anchor working. `run()`'s signature, `Completed`'s fields, the defaults and nearly every number match their source.

What stops it is one repository setting and three places where a public reader is told more than the evidence holds:

- the security policy sends reporters to a GitHub form that is switched off (H1);
- the README says Perl's `t/` suite runs on all four systems, but CI runs it on Linux x86-64 only (M1);
- the security policy implies that a release rebuilds to the same bytes, but the build is not byte-reproducible (M2);
- the changelog drops the caution that the module cache holds a preload image's hash seed (M3).

The owner fixes H1 in the repository's settings. M1 to M3 and the Lows fit in one small commit to `README.md`, `CHANGELOG.md` and `SECURITY.md`. No code changes.

## Findings

### High

**H1. `SECURITY.md` sends reporters to private vulnerability reporting, which is switched off on this repository.**

- **Where.** `SECURITY.md:7`: "Please report privately through GitHub: the **Security** tab of this repository, then **Report a vulnerability**. Do not open a public issue."
- **Evidence.** `gh api repos/ClayGendron/wasi-perl/private-vulnerability-reporting` returns `{"enabled":false}` (EXECUTED). With the setting off, the Security tab has no "Report a vulnerability" button (INFERRED, from GitHub's behaviour). The repository is already public (EXECUTED: `gh repo view`, `"visibility":"PUBLIC"`). So a reporter who follows the policy finds no private route. The only other way the page offers is a public issue, which it forbids.
- **Fix.** Before the tag, the owner turns on Settings → Code security → Private vulnerability reporting. Then check again with the same `gh api` call. No file changes.

### Medium

**M1. The README says Perl's `t/` suite runs on all four systems. CI runs it on one.**

- **Where.** `README.md:29`: "**Native behaviour.** Every release runs Perl's own `t/` suite, a set of agent-style one-liners …, and sandbox escape tests, on Linux (x86-64 and arm64), macOS (arm64) and Windows (x86-64)."
- **Evidence.** The `perl-t` job has `runs-on: ubuntu-24.04` and no matrix (READ: `.github/workflows/ci.yml:451-454`). The one-liners and the escape tests do run on all four, in the `test` matrix (READ: `ci.yml:248-255,314`). The old README made the same claim in different words (READ: `git show origin/dev:README.md`, line 13). This PR moved that claim into a highlight, where more readers will see it. The changelog's own "Judged by" line names no systems for the `t/` suite, so it is accurate (READ: `CHANGELOG.md:56`).
- **Fix.** For example: "Every release runs Perl's own `t/` suite on Linux x86-64, and agent-style one-liners compared byte for byte with native perl 5.42.3, plus the sandbox escape tests, on Linux (x86-64 and arm64), macOS (arm64) and Windows (x86-64). Two one-liners differ on Windows, because its filesystem does."

**M2. `SECURITY.md` treats a difference from a rebuild as a vulnerability, but the build is not byte-reproducible.**

- **Where.** `SECURITY.md:14`: "**The release supply chain.** A release asset that fails attestation, or whose bytes differ from what its pins rebuild."
- **Evidence.**
  - `perl.c` writes `__DATE__` and `__TIME__` into `perl -V`, so every recompile changes `perl.wasm` and `perl-reactor.wasm` (READ: `context/roadmap.md:69`, still an open item; `context/specifications/001-…:93`).
  - The preload-image memo saw three different SHA-256s from three rebuilds of the same inputs (READ: `context/research/2026-11-24-the-preload-image-measured.md:133`).
  - No script or recipe sets `SOURCE_DATE_EPOCH` or `PERL_BUILD_DATE` (EXECUTED: `grep` over `scripts/` and `recipes/`).
  - Only the `wasm-opt` pass is deterministic, which is what `CHANGELOG.md:24` claims, and that claim is accurate.
  - The sentence comes from wasi-python's policy (READ: its `SECURITY.md`), where a rebuild may match. Here every asset would "differ from what its pins rebuild". So the sentence implies a property the release does not have, and it invites reports that are not vulnerabilities (INFERRED).
- **Fix.** Keep "A release asset that fails attestation". Drop the rebuild clause, or say outright: "A rebuild from the pins does not yet give the same bytes: `perl -V` holds the build time."

**M3. The changelog drops the caution that the module cache holds a preload image's hash seed.**

- **Where.** `CHANGELOG.md:43`: "keep the image and its saved file as private as a key". The old entry said "keep the image, its saved file (written at 0600) and the module cache as private as a key" (READ: `git show origin/dev:CHANGELOG.md`, line 12).
- **Evidence.**
  - `docs/snapshots.md:78` says: "The saved file holds the seed, and so does the module cache: an image's compiled `.cwasm` carries its data. A cache shared between embedders shares their images' seeds." (READ)
  - The README's cache section warns about the cache only as native code (READ: `README.md:160`).
  - So a reader of the release page or the README is never told that sharing the cache shares the seed.
  - `CHANGELOG.md:29` also says, without a qualifier, that "Perl's hash order, its internal random state and `srand` cannot be guessed from the time a call started". The statement is true. But a call from an image shares that image's hash seed, and the guest can read it with `Hash::Util::hash_seed()` (READ: `docs/sandbox.md:72`). Line 43 covers this only for a reader who connects the two bullets.
- **Fix.**
  - At line 43: "keep the image, its saved file and the module cache (which holds the compiled image, seed included) as private as a key".
  - At line 29, add: "A call from a preload image shares that image's hash seed."

### Low

**L1. Behaviour differences a user needs have no place left in the README or the "differences" document.**

- **Evidence.**
  - The old README ended its paragraph with "It also says that `File::Find` needs a `cwd` to give the right answer" (READ: `git show origin/dev:README.md`, line 13). The old changelog said that without one, `File::Find` "dies 'Can't cd to /' or finds nothing".
  - The new README and changelog drop the caveat. It now lives only in `docs/fast-perl.md:85`, not in `docs/sandbox.md` (EXECUTED: `grep`).
  - Yet the new README index (`README.md:48`) and changelog (`CHANGELOG.md:51`) both present `docs/sandbox.md` as "what differs from native Perl".
  - Some differences are in no document under `docs/`, before or after this PR (EXECUTED: `grep -i "chmod\|TZ\|chown\|localtime" docs/*.md` finds nothing): `chmod` and `chown` are not implemented, and `$ENV{TZ}` does not change `localtime` (READ: `tests/perl_t/exclusions.toml`, `op/filetest.t`, `op/stat.t`, `op/tie_fetch_count.t`, `op/time.t`).
- **Fix.** Put the `File::Find` sentence back in the README's Fast Perl bullet, or add it to `docs/sandbox.md` § "Differences from native that remain". Add a roadmap item to list `chmod`, `chown` and `TZ` there. That second change is not needed for this PR.

**L2. "`wasi-perl run` prints the same" overstates the command line.**

- **Where.** `CHANGELOG.md:20` and `:39`.
- **Evidence.** `Completed` has eight fields (READ: `src/wasi_perl/runner.py:121-128`). The command prints six of them: no `files` and no `image_sha256` (READ: `src/wasi_perl/cli.py:226-235`). It also has no option for mounts or a snapshot. `README.md:150` gives the six keys correctly.
- **Fix.** "`wasi-perl run [OPTIONS] -- ARG...` prints the result as one JSON line."

**L3. The changelog no longer says when a call given an image silently runs `perl.wasm` instead.**

- **Evidence.** The old entry said: a call whose `env` names a variable Perl reads only at start-up (the hash seed's, the locale's, `PERL_UNICODE`, `PERLIO` and others) runs `perl.wasm`, and a making may not set one (READ: old `CHANGELOG.md:12`). The runner does this (READ: `runner.py:281-286`; `Completed.image_sha256` is then `None`, `runner.py:116-118`). The new line 43 does not mention it, and its link text names what an image keeps, not this fallback.
- **Fix.** Add one sentence: "A call whose `env` sets a variable Perl reads only at start-up, such as `LC_ALL` or `PERL_HASH_SEED`, runs `perl.wasm` instead, and its `image_sha256` is `None`."

**L4. No figure in the new section points to its evidence.**

- **Evidence.** The old 0.1.0 and Unreleased text cited a memo under `context/research/` 9 times. The new section cites none (EXECUTED: `grep -c context/research`). Every figure I checked does match its memo (see "What was checked and held"). But a public reader cannot find the source of "about 45 ms" or "1.4–1.8 ms", and constitution §4.10 says claims carry their evidence.
- **Fix.** Add one closing line: "The figures come from the memos under [`context/research/`](https://github.com/ClayGendron/wasi-perl/tree/v0.1.0/context/research), each with the commands that produced it."

**L5. A known way the process can still abort is in no user document.**

- **Evidence.** After 023, a `run()` still writing on a daemon thread when Python 3.11 finalizes can still end with "panic in a function that cannot unwind" (READ: `context/roadmap.md:74`; the 023 review, M2). It was not a regression, and it is rare. But no document under `docs/` or the README mentions it (EXECUTED: `grep -i "daemon\|cannot unwind" docs README.md`). Dropping the "Fixed" entry was right, since no release carried the bug.
- **Fix.** Add one bullet under the README's "Not protected", or a "Known issues" line in the changelog: "On Python 3.11, a `run()` still running on a daemon thread when the interpreter exits can abort the process."

**L6. PR #34's description describes the first commit, not the PR as it now stands.**

- **Evidence.** The body says the Unreleased entries move "after the existing four parts", that "A line says their before-and-after figures compare against the first write-up", and that the extraction gives "52 lines" (READ: `gh pr view 34`). The second commit rewrote the section. There is no such line now, and the extraction gives 57 lines (EXECUTED). The body also does not mention the README, `SECURITY.md`, `pyproject.toml` or the banner.
- **Fix.** Update the PR body. Keep its closing plan: fast-forward `main` to `dev`, then push `v0.1.0`.

**L7. The wasmtime version floor reads as if every release line has a fix.**

- **Where.** `SECURITY.md:26`: "needs 51.0.0, 50.0.3, 49.0.7, 48.0.10 or 36.0.22 or later on its line."
- **Evidence.** The advisory's patched versions are 36.0.22, 48.0.10, 49.0.7 and 50.0.3, and 51 is outside every vulnerable range (EXECUTED: `gh api repos/bytecodealliance/wasmtime/security-advisories/GHSA-f2pq-268w-886c`). The range `>=37.0.0, <48.0.10` has its first fix at 48.0.10. So lines 37 to 47 have no fix of their own. A reader on 40.x could read "or later on its line" as meaning a 40.x fix exists. The list is otherwise right. It also covers the later wasmtime fixes that wasi-python lists separately, such as GHSA-m63x-6p34-q65x, fuel under-counted across a `longjmp`, which matters to Perl's `die` (INFERRED, from comparing the versions).
- **Fix.** Add: "Lines 37 to 47 have no fix; use 48.0.10 or later."

### Nits (no action needed)

- `context/research/2026-12-05-the-readme-banner/make_banner.py` is wasi-python's script, unchanged, as the memo says. Its docstring does not say so. `AGENTS.md:18` asks that of adapted files, though that rule concerns code outside `context/`.
- `README.md:31` uses "guest" before `README.md:71` defines it. `CHANGELOG.md:7` and `README.md:24` say "kept apart from the host process". A reader could take this to mean a separate process, but the guest runs inside the host's process. "Kept apart from the host" reads more cleanly.
- The README links to `main`, and the changelog links to `v0.1.0`. On PyPI, version 0.1.0's page will show later documents as `main` moves. The memo says this is deliberate (READ). It is acceptable.
- `README.md:67` lists `Completed`'s fields without `image_sha256`. This predates the PR.
- The licence badge reads `LICENSE` and so shows Apache-2.0 alone, while the wheel's licence is compound. `README.md:177` says so.
- Highlight `CHANGELOG.md:16` summarises the 177 exclusions as "processes, signals and the like". They include 3 marked `bug` and 6 WASI differences. Line 56 gives the full breakdown, so this is accurate enough.

## Before the tag (not findings, for the owner's checklist)

- **PyPI.** `wasi-perl` does not exist on PyPI yet (EXECUTED: `https://pypi.org/pypi/wasi-perl/json` gives 404). So the trusted publisher must be registered as a *pending* publisher: owner `ClayGendron`, repository `wasi-perl`, workflow `release.yml`, environment `pypi`. I could not check PyPI's side.
- **The `pypi` environment.** The repository has no environments (EXECUTED: `gh api …/environments`, `total_count: 0`). GitHub creates `pypi` the first time a job uses it, with no protection rules (INFERRED). Add a required reviewer first if the owner wants a manual gate before publishing.
- **Order.** The README's banner, badges and links name `main`, which today holds only `LICENSE` (EXECUTED: `git ls-tree origin/main`). `main` is an ancestor of `dev`, so the planned fast-forward works (EXECUTED: `git merge-base --is-ancestor`). Fast-forward `main` before pushing the tag, or the PyPI page will show a broken banner and broken links until it moves.
- **The date.** The heading says `2026-12-05`. If the tag is pushed on a later day, change the date to match.
- **CI on the head** was still running when I looked: `lint` passed, and the build was pending (READ: `gh pr checks 34`).

## What was checked and held

- **The API line.** `run(argv, *, grants, mounts, env, stdin, snapshot, cwd, fuel, deadline_s, memory_bytes, output_bytes, cache_dir, artifacts, max_file_calls)` is the signature in its order (READ: `runner.py:248-264`). `Completed(exit_code, stdout, stderr, trapped, fuel_used, truncated, files, image_sha256)` gives the fields in their order (READ: `runner.py:121-128`). The defaults match: 60 s, 1 GiB, 16 MiB, and 10,000 file calls (READ: `runner.py:66,73`). "Never raises for anything the program does" matches the docstring (READ: `runner.py:270-271`).
- **The counts.** 226 one-liner cases (EXECUTED: `tomllib` over `cases.toml`). 2 Windows-only accepted differences (EXECUTED: `known_differences.toml`). 177 exclusions, split 143 / 11 / 2 / 6 / 6 / 6 / 3 by reason, whose `ok_at_least` floors sum to 19,052 (EXECUTED). All 226 cases run on the four `test` legs (READ: `ci.yml:314,338`).
- **The figures, each against its memo (READ):**
  - JSON: 45 ms against 1,250 ms, and 370 M against 11,156 M (`json-csv-and-diff-measured.md:19`).
  - CSV: 1,511 M against 18,215 M (`:24`).
  - Image: "five" in 4.9–5.3 ms against 22.8–24.2 ms, and `-e 1` 0.64–0.76 ms dearer (`preload-image-measured.md:16,42`).
  - Reads and writes: grep 61.3 ms and `-pi` 122.4 ms (`guests-reads-and-writes-measured.md:15-16`).
  - wasm-opt: 8.1% smaller and 2.0–3.4% fewer instructions (`wasm-opt-measured.md:11-12`).
  - Fixed cost: a bare warm call 1.40–1.78 ms, and a writable call 2.67 ms (`runners-fixed-cost-measured.md:22,207`).
  - The library index: 1,728 names (`library-index-measured.md:28`).
  - Every one is qualified "on one Linux VM" where it is a time.
- **The advisory.** GHSA-f2pq-268w-886c is a wasmtime advisory (high, published 2026-11-19) for a Windows drive-prefixed escape (EXECUTED: `gh api`). The runner refuses any wasmtime-py major other than 51 with an `ImportError` at the first call (READ: `src/wasi_perl/_engines.py:45-70`).
- **The release notes.** `release.yml`'s awk, run on `CHANGELOG.md` with `version=0.1.0`, gives 57 lines. They are identical to `CHANGELOG.md:6-62`, from the intro paragraph to "Verify a download" (EXECUTED: `diff`). The empty `## Unreleased` above them is skipped. The version holds no `a`, `b` or `rc`, so the release is not marked a pre-release (READ: `release.yml:141`). `__version__` is `0.1.0` (READ: `src/wasi_perl/__init__.py:38`).
- **Attestation.** `attest` signs all six assets, the wheel and sdist among them, then verifies each with `gh attestation verify`. So "Verify a download" in both files describes what the workflow does (READ: `release.yml:84-112`).
- **Links.**
  - The new files hold no relative link except `#the-module-cache` (EXECUTED: `grep`).
  - Every `blob/v0.1.0/…`, `blob/main/…` and `raw…/main/…` target exists on this branch: five docs, three SVGs, `LICENSE`, `SECURITY.md` and `CHANGELOG.md` (EXECUTED: `git cat-file -e`).
  - `#documentation` and `#not-protected` name real headings (READ: `README.md:45,164`).
- **PyPI rendering.** `readme_renderer` keeps the `<picture>` and its `<img>`, drops both `<source>` tags, as the memo says, and keeps all six badges (EXECUTED). It writes the heading as `id="user-content-the-module-cache"` and rewrites the link to `#user-content-the-module-cache`, so the in-page link works on PyPI (EXECUTED).
- **`pyproject.toml`.** `validate-pyproject` reports "Valid file". All ten classifiers are in `trove-classifiers` (EXECUTED). There is no `License ::` classifier, as an SPDX `license` expression requires (READ).
- **The README check.** `test_the_page_is_linked_from_the_readme_and_the_modules_page` passes: the README still holds `docs/fast-perl.md` inside an absolute URL (EXECUTED).
- **The banner.** The three SVGs are outlines with one `fill` each: `#1f2328` for the fallback and light versions, `#f0f6fc` for the dark one. They load no font (EXECUTED: `grep`). No font file is in the repository (READ: the memo).
- **Nothing a user needs was lost from the old 0.1.0 section,** apart from M3, L1 and L3. Its requirements are kept: exception handling, now with SIMD128, and Python 3.11 with `wasmtime>=51,<52`. So are the refusals, the exit statuses, the descriptors, special files and the cache rules. The uv hard-link note and the cache's location moved to "The module cache" in the README word for word (READ: the diff).
- **The rules.** No file under `src/`, `tests/`, `scripts/` or `recipes/` changed (READ: `git diff --stat`). Both commits carry the model trailer (READ: `git log`).

## Runs

| command | result |
|---|---|
| `uv run ruff check src tests` (EXECUTED) | All checks passed |
| `uv run ruff format --check src tests` (EXECUTED) | 59 files already formatted |
| `uv run pytest -m "not slow" -q` (EXECUTED) | 244 passed, 419 skipped, 701 deselected; the skips are guest checks, since this checkout has no built artifact set |
| `pytest tests/oneliners/test_fast_perl.py::test_the_page_is_linked_from_the_readme_and_the_modules_page` (EXECUTED) | 1 passed |
| `release.yml`'s awk on `CHANGELOG.md`, `version=0.1.0` (EXECUTED) | 57 lines, identical to `CHANGELOG.md:6-62` |
| `uvx validate-pyproject pyproject.toml`; `trove-classifiers` lookup (EXECUTED) | valid; 10 of 10 classifiers known |
| `python -m readme_renderer README.md` (EXECUTED) | renders; `<picture>`'s `<img>` and six badges kept; anchor rewritten to `user-content-` |
| `gh api …/private-vulnerability-reporting` (EXECUTED) | `{"enabled":false}` |
| `gh api …/wasmtime/security-advisories/GHSA-f2pq-268w-886c` (EXECUTED) | patched 36.0.22, 48.0.10, 49.0.7, 50.0.3 |
| `curl https://pypi.org/pypi/wasi-perl/json` (EXECUTED) | 404, a new project |
| `uv build` (not run) | `license-files` names `src/wasi_perl/artifacts/…`, which needs the assembled set, absent here; CI's build job covers it |

## Round 2

The coordinator answered round 1 in one commit, `928897e` (`928897e5b31bff0ae26e51c17539848ebbbedaa3`). It changes `CHANGELOG.md`, `README.md`, `SECURITY.md` and the banner script's docstring: 23 lines added and 14 removed (READ: `git show 928897e`). It answers two findings in writing, H1 and part of L1, and updates the PR body for L6. I re-read each change against the same evidence as in round 1.

### Each round-1 finding

- **H1, answered in writing, still open.** Private vulnerability reporting is still off (EXECUTED: `gh api …/private-vulnerability-reporting`, `{"enabled":false}`). The updated PR body puts "enable private vulnerability reporting" first on the owner's list, before the fast-forward of `main` and the tag (READ: `gh pr view 34`). I accept that answer for the merge into `dev`:
  - GitHub shows a repository's security policy from its default branch, `main` (INFERRED).
  - `main` today holds only `LICENSE`.
  - So no reader is sent to the closed form until `main` moves.
  - The setting must be on before that fast-forward.
- **M1, fixed.**
  - `README.md:29` now says the one-liners and escape tests run on the four systems, "and Perl's own `t/` suite on Linux".
  - `CHANGELOG.md:16` says the suite "runs on Linux".
  - Both match `ci.yml:451-454`, where the only runner is `ubuntu-24.04`, which is x86-64 (READ).
  - "Linux" without "x86-64" is accurate. It is simply less exact than the one-liners' list.
- **M2, fixed.**
  - `SECURITY.md:14` no longer mentions rebuilds. The in-scope case is now an asset that "fails attestation", or one whose attestation ties it to a workflow or commit other than this repository's release workflow at the release's tag.
  - That is what `release.yml:103-112` checks with `--signer-workflow …/release.yml@$GITHUB_REF --source-ref $GITHUB_REF` (READ).
  - Nothing in the file now implies a byte-reproducible build.
- **M3, fixed.**
  - `CHANGELOG.md:43` now reads "keep the image, its saved file and the module cache, which holds the image's compiled form, as private as a key". That matches `docs/snapshots.md:78` (READ).
  - `CHANGELOG.md:29` adds "Calls from one preload image share that image's seed (below)", which matches `docs/sandbox.md:72` (READ).
- **L1, fixed in part. The rest is answered in writing.**
  - The README's documentation index now says Fast Perl explains "why `File::Find` needs a `cwd`" (`README.md:49`). The page does explain it (READ: `docs/fast-perl.md:85`).
  - The gaps for `chmod`, `chown` and `TZ` are left for a later docs change. I accept that. Those gaps predate this PR, and none of the new text claims they are documented.
  - **Fix.** Add a roadmap item for them in that later change, so they are not lost.
- **L2, fixed.**
  - `CHANGELOG.md:39` now reads: "runs one call and prints its exit code, output, trap, fuel and truncated streams as one JSON line; mounts and preload images are for Python callers".
  - That matches the six keys in `cli.py:226-235` (READ).
  - The highlight at `:20` now says "prints a call's result as one JSON line", which is accurate.
- **L3, fixed.**
  - `CHANGELOG.md:43` now says that a call whose `env` names a start-up variable, "such as `PERL_HASH_SEED` or a locale variable", runs `perl.wasm`, with `image_sha256` set to `None`.
  - That matches `runner.py:116-118,281-286` and the list at `docs/snapshots.md:98` (READ).
- **L4, fixed, with one word too many (R2-L1).** `CHANGELOG.md:60` adds a pointer to `context/research/` at `v0.1.0`. That folder is in git, so the link will resolve once the tag exists (READ: `git ls-tree`).
- **L5, fixed, with the scope slightly too narrow (R2-L2).** A new section, "Known issue" (`CHANGELOG.md:62-64`), covers the daemon-thread abort and gives the remedy: let calls finish, or join their threads.
- **L6, fixed.** The PR body now describes the whole PR, including the known issue, `readme_renderer`, `validate-pyproject`, and the owner's list in order (READ: `gh pr view 34`). The PR title is still the first commit's, "fold Unreleased into the 0.1.0 section". That is a nit.
- **L7, fixed.**
  - `SECURITY.md:26` now reads "51.0.0 or later, or at least 50.0.3, 49.0.7, 48.0.10 or 36.0.22 on those lines".
  - It no longer implies a fix on lines 37 to 47.
  - It still matches the advisory's patched versions (EXECUTED in round 1: `gh api …/GHSA-f2pq-268w-886c`).
- **Nits.**
  - "Kept apart from the host" replaces "… host process" in both files.
  - `README.md:67` now names `image_sha256`.
  - `README.md:31` no longer says "guest". But the documentation index still uses the word, at `README.md:48` and `:50`, before `:71` defines it. No action is needed.
  - `make_banner.py`'s docstring now names wasi-python's script. It also says "unchanged", although the commit just added two lines to that docstring. The memo makes the same claim at `context/research/2026-12-05-the-readme-banner.md:25`. That is harmless.

### New in round 2

**R2-L1. The memo line says "every figure", but the counts come from the tests, not from memos.**

- **Where.** `CHANGELOG.md:60`: "Every figure in these notes comes from a measurement memo under `context/research/`, with the command that produced it."
- **Evidence.**
  - The speed, size and instruction figures are in memos (READ: round 1, "What was checked and held").
  - "Judged by" gives counts from test files: 616, 439 and 177 files, the 143 / 11 / … split and the 19,052 floor from `tests/perl_t/exclusions.toml`, and the 226 cases from `tests/oneliners/cases.toml` (EXECUTED in round 1).
  - The line sits directly under those counts, so it reads as covering them.
- **Fix.** Write "Every time, size and instruction count in these notes comes from …". Or leave it as is: a reader looking for the counts will find the files named in the bullets themselves.

**R2-L2. The known issue names Python 3.11 only, but 3.12 is untested and probably affected.**

- **Where.** `CHANGELOG.md:64`: "Under Python 3.11, a `run()` still writing …".
- **Evidence.**
  - Spec 023 found the hazard on 3.11.
  - It read that 3.13 hangs such a thread instead (gh-87135).
  - It says of 3.12: "not read; it is INFERRED to exit as 3.11 does" (READ: `context/specifications/023-…:47`).
  - The 023 review saw the panic message printed on 3.11 in 20 of 20 daemon runs. The process still exited 0 in all 30 counted runs. So an abort here is INFERRED: Rust's abort races the interpreter's own exit.
  - "Can abort" is a fair summary. "Under Python 3.11" is narrower than the evidence supports.
- **Fix.** Write "Under Python 3.11, and probably 3.12, …". Or write "Under Python 3.11 and 3.12 …", and say in the spec that 3.12 was inferred, not tested.

**R2-N1 (nit).** `CHANGELOG.md:68` and `SECURITY.md:33` give `gh attestation verify perl.wasm --repo ClayGendron/wasi-perl`. That command does not pin the signing workflow, so it is weaker than the new in-scope wording, which names the release workflow at the tag. Today it makes no difference, since only `release.yml` attests (EXECUTED: `grep attest .github/workflows/ci.yml` finds nothing). Adding `--signer-workflow ClayGendron/wasi-perl/.github/workflows/release.yml` would make the command check what the policy says.

### What the fix commit could have broken, checked

- `release.yml`'s awk on the new `CHANGELOG.md` gives 63 lines, identical to `CHANGELOG.md:6-68`. It includes the memo line, "### Known issue" and "### Verify a download". The only `## ` headings are `Unreleased` and `0.1.0` (EXECUTED).
- `README.md` still renders with `readme_renderer` (EXECUTED).
- `test_the_page_is_linked_from_the_readme_and_the_modules_page` passes (EXECUTED).
- `ruff check src tests` passes; no file under `src/` or `tests/` changed (EXECUTED; READ: `git show --stat`).
- The commit carries the model trailer (READ).
- **CI.** CI on `928897e` (run 47529114166) was pending when I looked, and the run on `358c75e` was still in progress (EXECUTED: `gh run list --branch release/0.1.0`). The change touches only Markdown and a docstring under `context/`, so nothing CI checks should move (INFERRED). Merging still waits for green, as `AGENTS.md` step 6 says.

### Runs, round 2

| command | result |
|---|---|
| `git show 928897e` (READ) | 4 files, +23 −14 |
| `release.yml`'s awk, `version=0.1.0` (EXECUTED) | 63 lines, identical to `CHANGELOG.md:6-68` |
| `python -m readme_renderer README.md` (EXECUTED) | renders |
| `pytest …::test_the_page_is_linked_from_the_readme_and_the_modules_page` (EXECUTED) | 1 passed |
| `uv run ruff check src tests` (EXECUTED) | All checks passed |
| `gh api …/private-vulnerability-reporting` (EXECUTED) | `{"enabled":false}`: H1 is still the owner's to do |
| `gh pr view 34` (EXECUTED) | the body is current; the owner's list starts with enabling private reporting |
| `gh run list --branch release/0.1.0` (EXECUTED) | CI on `928897e` pending |

## Verdict, round 2

**Lands, round 2, on green CI.** M1, M2, M3, L2, L3, L6 and L7 are fixed. L4 and L5 are fixed, with two one-word refinements left (R2-L1 and R2-L2). Neither misleads enough to hold the merge, and either can go in this PR's next commit or the next one. L1's remaining gaps are answered in writing. H1 is not fixed: it is a repository setting, and it is first on the owner's pre-tag list. Private vulnerability reporting must be on before `main` is fast-forwarded, since that is when this policy becomes the repository's public one. After that come the other pre-tag steps under "Before the tag": a pending PyPI publisher for the `pypi` environment, `main` before the tag, and the date in the heading.

## Author's response to round 2

R2-L1, R2-L2, R2-N1, the two leftover nits and a roadmap item for L1's remainder are in a4b2056, wording only. H1 is on the owner's checklist: private vulnerability reporting is enabled before `main` moves.
