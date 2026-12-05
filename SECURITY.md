# Security policy

wasi-perl is a sandbox: people use it to run Perl they do not trust. A way out of the sandbox, or around one of its limits, is a vulnerability.

## Reporting

Please report privately through GitHub: the **Security** tab of this repository, then **Report a vulnerability**. Do not open a public issue for a security problem.

Include what you ran, what happened, and what you expected. A reproducer that uses `wasi_perl.run`, the `wasi-perl` command or the release's `perl.wasm` is the most useful. A fix is released as soon as it is ready, and the advisory credits you unless you ask otherwise.

## Supported versions

Only the newest release is supported; a fix goes into the next release, and older releases are not patched.

## In scope

- **The sandbox boundary.** A guest program that reaches a host file outside the folders and mounts it was given, the network, a host process, or host memory. The same for any way out through the WASI calls `perl.wasm` imports.
- **The refusals.** A guest that starts a process, sends a signal or installs a signal handler despite the refusals that [the sandbox](https://github.com/ClayGendron/wasi-perl/blob/main/docs/sandbox.md) lists.
- **The limits.** A guest that runs past its deadline, fuel, memory, output or file-call cap, or a call that keeps host resources after it ends.
- **The runner.** Anything a guest does that makes `wasi_perl.run` raise, crash the host process, or return another call's result. The same for an argument that silently removes a limit or changes what the guest sees, and for a grant the runner should have refused.
- **Preload images.** A call from an image that sees another call's data, or an image whose seed or contents reach a guest that was not given it.
- **The release supply chain.** A release asset that fails attestation, or that its attestation ties to a workflow or commit other than this repository's release workflow at the release's tag.

## Upstream

The runner needs wasmtime-py 51 (`wasmtime>=51,<52`). It refuses any other major version with an `ImportError` before it runs a guest: a wasmtime-py older than 51 lets a guest on Windows reach outside its grant with a drive-relative name (GHSA-f2pq-268w-886c). An embedder who runs `perl.wasm` with their own wasmtime needs one with that fix: 51.0.0 or later, or at least 50.0.3, 49.0.7, 48.0.10 or 36.0.22 on those lines.

## Verify a download

Every release asset, the wheel and the sdist among them, carries a build provenance attestation signed by this repository's release workflow. To check one:

```
gh attestation verify perl.wasm --repo ClayGendron/wasi-perl \
  --signer-workflow ClayGendron/wasi-perl/.github/workflows/release.yml
```

## Out of scope

- What the README lists under [Not protected](https://github.com/ClayGendron/wasi-perl#not-protected), such as disk use in a writable grant, symbolic links a guest leaves there for your own program to follow, and timing side channels.
- A bug in an upstream component (Perl, a CPAN module, wasmtime) that does not cross the sandbox boundary. Please report it upstream; the pin moves when a fix ships.
- What an embedder's own mount provider does with the paths and bytes it receives.
