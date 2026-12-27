# dp1c — a DP-1 preservation capsule that proves itself

Prototype builds `*.dp1c` capsules per DP-1 v1.1.0 §9 and fills what the spec leaves blank: the engine layer (`/meta/engine/<layer>`, with a content-addressed `imageRef`) and the `repro.frameHash` in §5, computed by a harness driving Chromium over DevTools inside a pinned engine image (unshared network namespace, pinned clock and frame clock, viewport set before navigation).

Two inputs are supported: a directory of files, or a capture an FF1 already made in FF OS's offline-artworks store, which the capsule replays offline.

- **[SPEC-PROPOSAL.md](SPEC-PROPOSAL.md)** — proposed spec text, device integration, worked design decisions, and open choices
- **[DP1-DELTA.md](DP1-DELTA.md)** — delta against the DP-1 specification

## The claim it lets an owner test

A capsule is a file. Anyone with the file, the engine image it names, and a Linux machine with bubblewrap (or Docker via `verify-in-docker.sh`) can run `verify` offline, with no Feral File service anywhere, and get a yes or no: the work's files match what the publisher packed, and the work rendered inside the same engine with no render problems to a frame within the artist's declared tolerance (`--tolerance N`, a dHash distance, default 3; `0` requires exact pixels via pixel hash). Without the image, `--host` compares against the host's Chromium and reports a different-engine result, never `reproduced`.

## What it does

```bash
engine/build-engine.sh 2026/10/20 out/ [exact-chromium-pkg-url]        # once per engine: content-addressed rootfs + manifest
python3 dp1c.py build  WORKDIR --engine out/engine-<sha>.tar.zst --out work.dp1c [--entry index.html] [--title ..] [--source URL] [--provenance p.json] [--seed 0x..] [--created ISO] [--frames 60] [--pin-random SEED] [--tolerance N]
python3 dp1c.py import-capture --cache-root ~/.cache/offline-artworks --source <item.source URL> --engine out/engine-<sha>.tar.zst --out work.dp1c   # from an FF1's offline store
tools/ff1-cast.py <ff-cli device name> downloadPlaylistItem '{"item": {...}}'   # ask an FF1 to capture a work first; pull ~/.cache/offline-artworks over SSH
tools/onchfs-read.py <cid> workdir/   # read and verify an onchfs:// tree from the Ethereum contract (fxhash works), then build with --entry 'index.html?fxhash=0x...'
tools/web3-read.py 'web3://0x<contract>:1/<method>' workdir/   # read a work returned by a contract call (ERC-4804), pinned to a block
python3 dp1c.py verify work.dp1c [--engine out/engine-<sha>.tar.zst] [--host] [--allow-engine-mismatch] [--png out.png]
python3 dp1c.py sheet  work.dp1c --out sheet.png [--engine out/engine-<sha>.tar.zst] [--host] [--tile "Label=shot.png"]  # tolerance contact sheet
python3 dp1c.py info   work.dp1c
python3 dp1c.py keygen key.pem && python3 dp1c.py sign work.dp1c --key key.pem --role publisher
./verify-in-docker.sh out/engine-<sha>.tar.zst work.dp1c [work.dp1c.sig.json] [--require-signer did:key:...]   # Docker instead of bubblewrap
python3 tests/run.py                  # host-mode regression suite (~10s)
```

- **`build`:** copies files into `assets/`, hashes every file, renders once inside the pinned engine under bubblewrap with the network namespace unshared and capabilities dropped, refuses to write a capsule if any resource failed to load, any non-favicon HTTP error occurred, or an uncaught exception/worker/out-of-process frame fired (`--allow-render-errors` records them instead), and packs a deterministic archive whose SHA-256 is the capsule id. Same inputs and `--created` yield identical bytes.
- **`import-capture`:** imports an FF OS offline-artworks record (`items/<sha256(source)>.json`) and blobs into `assets/<sha256>` plus `meta/capture/resources.json`, carrying the DP-1 item verbatim and replaying via request interception with no network access (prototype limits: GET/HEAD only, one record per method+URL, bodies under 200 MB).
- **`sign`:** writes a detached Ed25519 signature over the capsule id to `<capsule>.sig.json` in DP-1 §7 shape (`did:key`). `verify --require-signer <did:key>` refuses unsigned, forged, or mismatched capsules; checks use `cryptography` when available or a built-in RFC 8032 verifier otherwise (`checkedWith`).
- **`verify`:** checks (1) every file under `assets/` against the manifest and playlist, (2) agreement across the three reference-frame records (playlist, `reference.json`, PNG pixels), and (3) a fresh render inside the pinned engine within tolerance on both row and column dHash axes (`exact` when tolerance is 0). Verdicts: `reproduced` (exit 0); `reproducedUnpinned`, `reproducedOnDifferentEngine`, `reproMismatch`, `renderProblems`, `assetsCorrupt`, `unsigned`, `signatureInvalid` (all exit 2). `verify --host` runs the host's Chromium even when the pinned engine image is cached, provided no explicit `--engine` is passed (omit `--engine` for host comparisons).
- **`sheet`:** generates a labeled contact sheet (reference, pinned render, `--host`, optional `--tile` captures, and a brightness probe) with row/column dHash distances and a sidecar JSON so an artist can choose a tolerance visually.

### The engine image

`engine/build-engine.sh` builds a deterministic rootfs tarball (`tar` sorted, mtime 0, numeric owner 0, single-threaded `zstd -19`, no checksum frame) from a dated Arch Linux package archive snapshot using rootless `pacman` inside `unshare -r` — holding Chromium, FF OS fonts (DejaVu, Liberation, Noto CJK), Python with Pillow/zstandard, and `setpriv`. Its SHA-256 is the engine id; the sidecar `engine-<sha>.json` records every package version and SHA-256. About 575 MB compressed (~1.7 GB unpacked); one image serves every capsule built with it.

## The engine image for the examples

Every capsule in `examples/` (`fidenza-503.dp1c`, `evolved-formula-22-1.dp1c`, `theres-no-distance-1.dp1c`, `han-digital-soul.dp1c`, `han-prodigy.dp1c`) names one engine image, `engine-f0d8ced3…a5390d400.tar.zst`, attached to the [engine-f0d8ced3 release](https://github.com/display-protocol/dp1-capsule/releases/tag/engine-f0d8ced3). Download it and pass it to `verify --engine` or `verify-in-docker.sh`.

## What is real and what is not

Real: both layouts (files and FF1 capture replay), the deterministic archive, the pinned engine image and its builder, the kernel-level offline render inside it with capabilities dropped, the DevTools-driven capture with pinned clock, frame clock, and viewport, the three-way asset and frame checks, the declared tolerance, exact reproduction across runs and across one Chromium version step, and the refusals.

Not yet real, in order of how much they matter:

1. **Cross-machine reproduction beyond one pair.** Measured once: an x86-64 Linux laptop under bubblewrap and an Apple Silicon Mac mini running the image under Rosetta in Docker gave the same hash for the examples. SwiftShader and Skia may still take CPU-specific paths on other hardware; wider verification (including an FF1 and an x86-64 Docker host) is needed.
2. **Bit-exact engine rebuild.** Install scriptlets run during the build and generate caches. The manifest records every package file's SHA-256 so a rebuild can be checked against the image digest, but a matching rebuild has not yet been demonstrated. The blob on IPFS plus Arweave is the real pin; the recipe is the fallback.
3. **The engine in 2036.** The image runs under bubblewrap today and imports as an OCI container. Running it under x86-64 emulation with a pinned kernel and CPU model is the long-term path and has not been exercised.
4. **Who signs.** Example capsules are signed with a prototype key. Production signing keys and where their `did:key` is published are open.
5. **On the device.** Capture happens on the FF1 and import runs on a laptop. Capture-to-capsule and the verify loop inside `feral-controld` are specified in [SPEC-PROPOSAL.md](SPEC-PROPOSAL.md) ("How this fits the device") and not built.
6. **Which frame.** Frame 60 is a default, not the artist's statement; CSS animations and video run on compositor time and are not yet under the frame clock (decision 4). Tolerance is decided (decision 5); artist sign-off signatures are specified in decision 1 and not built.

## Why this and not a screenshot

A screenshot proves what the publisher saw. A capsule lets the owner re-derive it, inside the same engine, with nothing else reachable. The difference is what has to be trusted: the file and the image, not the publisher.

## License

The code is under the Mozilla Public License 2.0 (`LICENSE`), as the other DP-1 tools are. The works in `examples/` are their artists'; that license does not cover them.
