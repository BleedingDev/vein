# Sharing build results with stock Blood 0.0.23

Use **one private local content-addressed store (CAS) per host and trusted account**, shared by that account's worktrees. Keep `VEIN_HOME` on local disk outside the checkout. Share results across compatible hosts via `VEIN_REMOTE_URL`. Never mount one host's `VEIN_HOME` as another's or sync live `.blood` directories.

Like [Gradle's build cache](https://docs.gradle.org/current/userguide/build_cache.html), VEIN looks locally first and saves remote results locally. The [flight lock](../crates/vein-runtime/src/singleflight.blood) coordinates builders using the same local store. Two hosts can still compile the same cold miss. The [remote protocol](../crates/vein-runtime/src/remote.blood) exchanges probe indexes, result records and blobs, not locks or compiler sessions. This resembles [Bazel's action cache and CAS](https://bazel.build/remote/caching), but the protocols are not interchangeable.

## Start locally

Put stock `blood` and its matching standard library on each host. With `blood` on `PATH`, start in a disposable, single-entry project with locked dependencies already fetched:

```sh
unset VEIN_WORKERS VEIN_REMOTE_TOKEN VEIN_REMOTE_WRITE
export VEIN_REMOTE_URL=
export VEIN_BLOOD_BIN=blood VEIN_DAEMON=off VEIN_LOG=1
blood --version
vein doctor
vein blood build --release -o app
```

Confirm stock 0.0.23, a working store and daemon mode `off`. Repeat the build unchanged. Expect `miss` then `hit` for a new cacheable build. Read the log note if not: `bypass` runs Blood without replay.

**Group hosts by compatibility, not commit.** Stock Blood 0.0.23 `check` performs type and ownership checks, not native code generation. Its key includes the host triple, compiler, standard library, arguments and semantic environment but not the native linker or SDK binaries. Explicit custom compiler paths, native builds and unknown versions retain the full toolchain identity. Match OS, architecture, CPU requirements, target, SDK, compiler and link tools. The [driver](../crates/vein-runtime/src/driver.blood) keys the target, normalized arguments, [selected environment](../crates/vein-runtime/src/invocation.blood) (including `CI` and `SDKROOT`) and [measured toolchain](../crates/vein-runtime/src/toolchain.blood), then validates recorded inputs and expected outputs. The [target check](../crates/vein-runtime/src/checkout.blood) bypasses explicit foreign-OS targets; it does not certify every CPU or system library. Keep uncertain groups on separate remotes or local only. Never disguise a platform or strip real inputs to force reuse.

**Bypass both caches for nonhermetic tests.** As [Nx explains](https://nx.dev/docs/features/cache-task-results), a live backend can change without any source change. For tests depending on services, time, external state or required side effects, run directly without cache credentials:

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test
```

`vein blood test` never looks up or publishes whole-run results. Blood controls its own verdict cache. Disabling uploads alone does not force execution.

## Enable the remote

On Unix, `vein blood`, `watch` and `doctor` read `~/.config/vein/remote` when neither `VEIN_REMOTE_URL` nor `VEIN_REMOTE_TOKEN` is set. Use an owned directory (0700) and regular file (0600), no symlinks. Set the HTTPS URL on line one, read token on line two, and **only on a trusted publisher** a separate write token on line three. Three lines enable uploads; `VEIN_REMOTE_WRITE=0` restricts the client to reads. An empty `VEIN_REMOTE_URL=` explicitly disables the remote. Never include secrets in arguments or source control. The compiler does not receive cache credentials.

- `vein serve` speaks plain HTTP. Terminate TLS in front of it and use HTTPS for network clients. Set distinct `VEIN_SERVE_TOKEN` and `VEIN_SERVE_WRITE_TOKEN` secrets. Without the second, the first also authorizes writes. A `file:///absolute/directory` remote relies on filesystem permissions instead.
- Inject `VEIN_REMOTE_URL` and a read-only `VEIN_REMOTE_TOKEN` into readers. Only a protected, trusted publisher gets the write token as `VEIN_REMOTE_TOKEN` and sets `VEIN_REMOTE_WRITE=1`. Keep untrusted jobs out of the writer's local store too. Restrict readers: artifacts and captured output may be sensitive. Digests detect corruption, not dishonest writers. See [trust boundaries](../SECURITY.md#trust-model-and-known-limits).
- Run `vein doctor` again. Health does not prove publication. Seed a new input with a **stored miss** on the writer; an existing local hit does not upload.

## Acceptance checks before expanding access

Use a dedicated test remote, fresh private stores and one change at a time. For each variant, run the same command without `vein` in a clean matching checkout. Compare exit status, stdout, stderr (excluding the VEIN log), output bytes and executable mode.

| Case | Required observation |
| --- | --- |
| Compatible reader, identical inputs | After the writer's miss, the empty reader logs `remote-hit`, then `hit` on repeat. Both outputs match stock. |
| Change a source to alter the result, then separately change `--release` to `--dev` | Each previously unseen variant misses or bypasses; neither returns the old result. |
| Incompatible host | With only the other platform's result seeded, never replay it. An explicit foreign-OS target bypasses even if Blood then rejects the build. |
| Live test | Change the external fixture between two direct test runs. Confirm actual execution and the changed verdict. |
| Server permissions | Set `VEIN_REMOTE_WRITE=1` for one new miss with the read token. Expect an upload refusal in the log and a miss on a fresh reader. Build success alone proves nothing about authorization. |
| Damaged result | Corrupt one output blob in an isolated copy of the test remote. An empty reader must not install those bytes. |
| HTTPS endpoint unreachable | A warm local hit still works. With dependencies present, a fresh input builds locally with a remote warning. Set `VEIN_REMOTE_URL=` for planned offline use. |

Stop sharing on any wrong replay. Disconnect the remote and use a fresh local store for investigation: disconnecting alone does not remove previously imported results.
