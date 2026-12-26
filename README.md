<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
  <img alt="VEIN: a content-addressed build cache for the Blood compiler" src="docs/media/banner-light.svg" width="100%">
</picture>

<br/>

[![CI](https://github.com/BleedingDev/vein/actions/workflows/ci.yml/badge.svg)](https://github.com/BleedingDev/vein/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-v0.2.0-c62a2f.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-informational.svg)](https://github.com/anomalyco/blood/releases/tag/v0.0.23)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-informational.svg)](#requirements)
[![Benchmarks](https://img.shields.io/badge/benchmarks-178%20runs%2C%20byte--identical-brightgreen.svg)](docs/BENCHMARKS.md)

<p>
  <a href="#quickstart">Quickstart</a> &nbsp;·&nbsp;
  <a href="#measured-benchmarks">Benchmarks</a> &nbsp;·&nbsp;
  <a href="#warp-remote-cas-vein-serve">Warp Remote CAS</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="docs/CLI.md">CLI Reference</a> &nbsp;·&nbsp;
  <a href="#honest-caveats">Caveats</a>
</p>

**Shared results for stock Blood 0.0.23**<br/>
[Local and remote setup, trust boundaries and acceptance checks](docs/SHARED-CACHE.md)

</div>

---

## Why VEIN?

This fork of [207studio-oss/vein](https://github.com/207studio-oss/vein) reuses verified `check`, `lint` and `build` results across worktrees and compatible hosts. One local store coordinates identical concurrent requests. A private remote shares completed results; it does not coordinate concurrent cold misses between machines. Compiler databases stay separate. Blood manages its own workers and test verdicts.

## Measured Benchmarks

**Historical upstream data, not a benchmark of this fork or Blood 0.0.23.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/benchmarks-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/benchmarks-light.svg">
  <img alt="VEIN measured benchmark medians against stock blood" src="docs/media/benchmarks-light.svg" width="100%">
</picture>

Medians on a real-world 22k-LOC Blood 0.0.19 workspace (122 `.blood` files, 21,963 lines, 11.4 MB release binary), on a Linux 6.12 x86_64 VM with an 8-core Intel Xeon, 15 GiB RAM and Clang/LLD 19.1.7. All 178 runs exited 0, and every release binary was byte-identical across stock `blood`, `vein-blood-driver` and `vein` (SHA-256 prefixes below).

### Cache hits: what VEIN accelerates

| Scenario | n | Stock `blood` | `vein` | Result | Output SHA-256 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Fresh worktree, release build** (local hit) | 5 | 19.898 s | **0.022 s** | **904.5× faster** | `f8c785123ce12950` (identical) |
| **Fresh worktree, `blood check`** (local hit) | 5 | 8.686 s | **0.007 s** | **1,240.9× faster** | no artifact |
| **Fresh worktree after a 1-line edit** (local hit) | 5 | 19.557 s | **0.029 s** | **674.4× faster** | `dc6a009f177eb75a` (identical) |
| **4 agents build the same commit at once, empty store** (wall; 1 compile + 3 coalesced) | 3 | 233.557 s | **50.791 s** | **4.6× faster** | `f8c785123ce12950` |
| **Warp Remote CAS: remote cache hit on an empty local store (loopback)** | 5 | 19.898 s fresh-worktree build · 47.437 s zero-cache cold build | **0.258 s** | **77.1× · 183.9× faster** | `f8c785123ce12950` (remote-hit) |
| No-op rebuild, same worktree (local hit) | 5 | 0.096 s | **0.049 s** | 2.0× faster | `f8c785123ce12950` |

The Warp Remote CAS row is a **remote cache hit on an empty local store over loopback**: VEIN compiled nothing, it downloaded the stored result, verified it and installed it. It is not a cold build. The ratios compare that hit against what stock `blood` needs for the same binary without a cache.

### Zero-cache and incremental compiles: what VEIN does not accelerate

| Scenario | n | Stock `blood` | `vein` | Result | Output SHA-256 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **True zero-cache cold build** (first miss, empty store, release) | 5 | 47.437 s | 52.101 s | **+9.8% slower** | `f8c785123ce12950` |
| 1-line edit, same worktree (incremental miss) | 5 | 8.980 s | 10.664 s | +18.8% slower | `dc6a009f177eb75a` |
| Zero-cache `blood check` (first miss) | 5 | 8.700 s | 11.516 s | +32.4% slower | no artifact |

When there is nothing to reuse, VEIN costs time: the first miss pays for hashing, staging and publishing, and part of the gap comes from `vein-blood-driver` itself, which was slower than stock `blood` on these compiles. **[docs/BENCHMARKS.md](docs/BENCHMARKS.md)** has the methodology, the driver-only column, min/max for every scenario and the raw CSV.

> [!NOTE]
> These runs predate the two bypass fixes in this release. To get past them, the benchmark removed one Windows-only `Link` line from the workspace and exported `BLOOD_TOOLCHAIN=local` for all three configurations. Without those workarounds VEIN bypassed every run (see [Honest caveats](#honest-caveats)). Neither workaround is needed any more; the benchmark has not been re-run on that workspace since.

<details>
<summary><strong>Run the built-in paired benchmark (<code>vein bench</code>)</strong></summary>

```sh
vein bench
```

`vein bench` generates a 41-file, 361-function Blood project in a temporary directory and runs VEIN and plain `blood` back to back, 6 samples per row, swapping which goes first each round. It reports warm hits, zero-cache misses into an empty store, a hit from a second worktree, remote cache hits on an empty local store (`file://` and `vein serve`), a one-file edit, a `vein watch` row and the three `VEIN_FORK` policies, then checks that every hit and miss had the expected disposition and that every hit was byte-identical. Its numbers describe that small generated project, not the table above.

</details>

---

## Quickstart

### Requirements

- [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) on a host Blood supports: Linux x86-64 or arm64 (glibc 2.27+, Clang 16+), macOS on Apple Silicon with the Xcode Command Line Tools, or Windows x86-64 (MSVC + LLVM/LLD). Only targets for the host OS are cacheable. Every other target (iOS, Android, WASM/WASI or another desktop OS) bypasses the cache and runs the compiler uncached.
- `git` and `bash` to build `vein-blood-driver`.

### 1. Install Blood and build `vein`

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh --version 0.0.23
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/BleedingDev/vein && cd vein
blood pkg fetch
blood build --release vein_cli.main -o vein
```

### 2. Install and verify

```sh
mkdir -p "$HOME/.local/bin"
install -m 0755 vein "$HOME/.local/bin/vein"
export PATH="$HOME/.local/bin:$PATH"
vein doctor
```

### 3. Use the cache

```sh
cd my-blood-workspace
VEIN_LOG=1 vein blood check
VEIN_LOG=1 vein blood build --release -o app
blood test
```

Use explicit commands, not a compiler alias. See [the CLI reference](docs/CLI.md).

## Warp Remote CAS (`vein serve`)

Follow the [shared cache guide](docs/SHARED-CACHE.md). Bind to loopback behind private HTTPS. Give readers and trusted publishers separate credentials. This fork serves cache objects, not compile jobs.

- **Protocol.** `GET`/`PUT` on `/v1/probes/<hex>`, `/v1/generations/<hex>` and `/v1/blobs/<hex>`, `HEAD` on blobs, and `/v1/health`. Uploads are checked on arrival: blob bytes must hash to their name, a generation must decode, match its digest and reference only stored blobs, and a probe may list only stored generations.
- **Verification on pull.** A pulled generation must match its BLAKE3 digest, belong to the requested key, have exit code 0 and pass the same input and output checks as a local hit; every blob is re-hashed before it enters the local store.
- **Auth.** `--token` or `VEIN_SERVE_TOKEN` guards every route, including `/v1/health`. Set `VEIN_SERVE_WRITE_TOKEN` as well to give uploads a separate token; reads then accept either one. Bearer tokens are compared in constant time.
- **Transport.** `vein serve` speaks plain HTTP. Put it behind a TLS-terminating proxy and point clients at `https://`. Clients refuse a plain `http://` remote that is not on loopback unless `VEIN_REMOTE_ALLOW_INSECURE_HTTP=1`, and send a token over it only with `VEIN_REMOTE_ALLOW_INSECURE_TOKEN=1`.
- **Shared volume.** `VEIN_REMOTE_URL=file:///mnt/shared/vein-cas` uses a directory instead of a server.

Anyone who can write to a remote can make clients replay the outputs they publish, so give write tokens only to builders you trust, such as CI. See [SECURITY.md](SECURITY.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#remote-cache).

---

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/media/architecture-light.svg">
  <img alt="VEIN architecture: classify, key, look up, replay or compile once" src="docs/media/architecture-light.svg" width="100%">
</picture>

VEIN checks local results, joins identical local work and queries the configured remote on a miss. Only a successful, undisturbed compile can publish a result. See [architecture](docs/ARCHITECTURE.md).

### Workspace layout

| Path | Responsibility |
| :--- | :--- |
| [`crates/vein-core`](crates/vein-core) | Pure domain model: BLAKE3 digests, cache keys (`UnitSpec`, `ProbeSpec`), generations, the binary codec, replay validation and the memory scheduler. No file, clock, network or process access. |
| [`crates/vein-sys`](crates/vein-sys) | OS layer: atomic writes, owner-only directories, file locks, processes with peak RSS, host memory and pressure. |
| [`crates/vein-runtime`](crates/vein-runtime) | The cache: CAS store, workspace and toolchain hashing, the driver pipeline, singleflight, sessions and forking, library bundles, the remote client and the `vein serve` server. |
| [`crates/vein-cli`](crates/vein-cli) | The `vein` command: `blood`, `doctor`, `status`, `du`, `verify`, `gc`, `serve`, `toolchain prime`, `daemon`, `watch`, `bench`. |
| [`patches/vein-driver.patch`](patches/vein-driver.patch) | Changes to Blood 0.0.19 that make `vein-blood-driver`: library bundles (`--lib-bundle`) and a shared resident daemon. |
| [`scripts/sync-driver.sh`](scripts/sync-driver.sh) | Builds and installs `vein-blood-driver` and its `std-store/` for the Blood version on your `PATH`. |

---

## CLI overview

| Command | What it does |
| :--- | :--- |
| `vein blood <args...>` | Run the Blood compiler through the cache; all arguments pass through. |
| `vein doctor` | Check the host, compiler, daemon mode, library bundle, store and remote. |
| `vein status` / `vein du` | Store contents, live leases and recorded memory peaks / disk usage per category. |
| `vein verify` | Re-hash the store offline; exit 1 on damage. |
| `vein gc [--cap SIZE] [--dry-run]` | Shrink the store to a cap (default `VEIN_CAP`, else 20 GiB). |
| `vein serve [--bind ADDR] [--dir DIR] [--token TOKEN]` | Run the Warp Remote CAS server (default `127.0.0.1:7878`). |
| `vein toolchain prime [--deps]` | Hash the toolchain now so the next build does not have to; `--deps` first seals the workspace's locked packages into a library bundle. |
| `vein daemon <start\|stop\|status>` | Manage the resident compiler daemon of this worktree, or the shared one. |
| `vein watch [--poll-ms N] -- <blood args...>` | Pre-warm the store after each settled edit by running the build. |
| `vein bench` | Measure cache behaviour on a generated project. |

Every flag, environment variable, bypass reason and exit code: **[docs/CLI.md](docs/CLI.md)**.

---

## Honest caveats

- **VEIN is not a cold-compile accelerator.** A true zero-cache cold build took 52.101 s under VEIN against 47.437 s stock (+9.8% first-miss cost); a 1-line incremental rebuild in the same worktree cost +18.8% and a zero-cache `blood check` +32.4%. VEIN pays off when results are reused: other worktrees, concurrent agents, CI runners, machines sharing a Warp Remote CAS, or repeated builds.
- **VEIN bypasses rather than guesses.** Native link inputs for the target OS (`c_sources`, `libs`, `lib_dirs`, `ld_flags`, `c_flags`, `include_dirs`, `frameworks` in `common` or the target's `Link` block), `BLOOD_*` variables that point at untraceable inputs (`BLOOD_STD_STORE`, `BLOOD_SYSROOT` and others), unknown flags, `--pgo` other than `off`, any `--target` for an OS other than the host's, `blood run` and `lint --fix` all run uncached. `VEIN_LOG=1` prints the reason.
- **Two bypass bugs were found while benchmarking and are fixed in this release.** A Windows-only `windows: Link { libs: ["ntdll"] }` block made VEIN bypass on Linux, and a workspace pinned to `toolchain: "0.0.19"` rejected `vein-blood-driver` unless `BLOOD_TOOLCHAIN=local` was exported. The unmodified workspace bypassed every run (cold 48.985 s vs 45.558 s stock). See the [CHANGELOG](CHANGELOG.md).
- **Tests always bypass VEIN.** Only Blood can reuse individual test verdicts.
- **No copy-on-write.** Replays copy verified blobs into staging and install them by atomic rename.
- **The library bundle did not pay off on a single zero-cache build.** `vein toolchain prime --deps` took 76.4 s, and the zero-cache build after it took 48.9 s (vs 52.1 s for a plain VEIN zero-cache build) and produced a different binary hash. It is optional.
- **One benchmark workspace, one machine.** The numbers come from one 22k-LOC workspace on one Linux x86-64 VM that was not idle (1-minute load averages are in the raw CSV), and the Warp Remote CAS numbers are remote cache hits from a loopback server, so they include no network latency.
- **Pre-alpha upstream.** Blood is early pre-alpha and VEIN tracks it exactly: use the pinned stock compiler, not historical driver patches.

---

## Verification

```sh
blood pkg fetch
blood check
blood test
python3 docs/media/render.py --check   # SVG charts still match docs/benchmarks/*.csv
```

`blood test` runs 341 unit and integration tests, many of them against the real compiler and small fake compilers. Three of them depend on the host: one expects `/root` to be mode `0700`, and two expect a directory's timestamps to change when a file is created and removed within a few milliseconds, which coarse kernel timestamps do not guarantee. They fail on some Linux VMs for that reason; [CONTRIBUTING.md](CONTRIBUTING.md#known-host-dependent-tests) has details.

---

## Documentation & Community

| Document | Description |
| :--- | :--- |
| **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** | Store layout, cache keys, the run pipeline, replay validation, singleflight, admission, sessions, remote cache and server |
| **[docs/CLI.md](docs/CLI.md)** | Every command, flag, environment variable, bypass reason and exit code |
| **[docs/BENCHMARKS.md](docs/BENCHMARKS.md)** | Methodology, hardware, every scenario with median/min/max/n, SHA-256 verification and the raw CSV |
| **[CHANGELOG.md](CHANGELOG.md)** | Release history, starting with `v0.1.0` |
| **[CONTRIBUTING.md](CONTRIBUTING.md)** | Crate boundaries, the soundness rule, tests and the PR checklist |
| **[SECURITY.md](SECURITY.md)** | Threat model and private vulnerability reporting |
| **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** | Community standards (Contributor Covenant 2.1) |

## License

MIT. See [LICENSE](LICENSE).
