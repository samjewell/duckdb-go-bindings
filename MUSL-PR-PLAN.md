# Plan: prebuilt musl/Alpine static libs for `duckdb-go-bindings` (issue #72)

> **This is a working/planning doc — do NOT commit it to the PR.** (`.gitignore` doesn't
> currently exclude it; keep it out of `git add`.)

Goal: make a Go program that uses `github.com/duckdb/duckdb-go-bindings` run on **Alpine
(musl)** out of the box, by shipping prebuilt **musl** static libraries — addressing
[duckdb/duckdb-go-bindings#72](https://github.com/duckdb/duckdb-go-bindings/issues/72)
(the "musl support" half).

---

## 1. Why this matters (the opportunity)

- Today, the default `go build` with these bindings links **glibc** static libs → **does not
  run on Alpine** (musl is a different libc, not just older glibc). Alpine is the *default*
  base image for Go containers, so this blocks a lot of would-be users.
- This is the **official** DuckDB Go binding, so fixing it upstream unblocks the whole
  Go+DuckDB+Alpine ecosystem (not just one consumer).
- A musl path already *exists* via the `duckdb_use_static_lib` tag (bring-your-own `.a`),
  but it's undocumented and requires building DuckDB for musl yourself. #72 asks for it to
  work **prebuilt / out of the box**.

## 2. What's already done (context + links)

- **Proven feasible end-to-end** in a sibling lab: a zig-cross-compiled, static-musl DuckDB
  runs on Alpine — plugin loads + a standalone `SELECT 21*2 = 42` runs on musl.
  - Lab repo (public, full write-up + reproducible `PLAN.md`): https://github.com/samjewell/zig-cc-lab
  - A prebuilt musl `libduckdb.a` (single amalgamation, **461 MB**, built with `zig c++`,
    DuckDB v1.5.4) exists locally at:
    `/Users/samjewell/fana/zig-cc-lab/stage4-duckdb/libduckdb-aarch64-musl/libduckdb.a`
- **Reference PR on a downstream consumer** (the Grafana plugin), green CI, builds static-musl
  for amd64+arm64 and smoke-tests on Alpine:
  [motherduckdb/grafana-duckdb-datasource#94](https://github.com/motherduckdb/grafana-duckdb-datasource/pull/94)
  (workflow: `.github/workflows/build-linux-musl.yml` in that branch — a good template).
- **Comment already posted on #72** proposing the design + offering to implement:
  https://github.com/duckdb/duckdb-go-bindings/issues/72#issuecomment-4814673383
- Related upstream issues the repo owner filed: `duckdb/duckdb#21424` (propose `zig cc` in
  DuckDB's own build to decouple glibc) and the plugin's `#80`.
- **No fork yet**: `samjewell/duckdb-go-bindings` does not exist — step 1 of the PR is to fork.

## 3. Honest assessment — this is a big, maintainer-design-dependent change

Unlike the plugin PR (a self-contained workflow), this touches the bindings' core model and
has real open design questions. **Get maintainer buy-in (via #72) on the approach before
investing in the full build.** The hard parts:

1. **No upstream musl libs to fetch.** The repo currently *fetches* DuckDB's prebuilt release
   zips (glibc only). DuckDB publishes **no** musl static-libs release → musl libs must be
   **built from source**.
2. **Go has no `musl` build constraint.** You cannot auto-distinguish musl from glibc at Go
   build time → consumers must opt in with a custom `-tags musl` (or some agreed mechanism).
3. **C++ runtime: libstdc++ vs libc++.** The existing prebuilt libs are gcc/**libstdc++**
   (`-lstdc++` in the cgo LDFLAGS). Our zig build uses **libc++**. The musl libs' runtime must
   match what Alpine consumers can link (see §6).
4. **Size / hosting.** Libs are committed **directly to git** (no LFS), each file <100 MB
   (GitHub's hard limit). The DuckDB *split* libs fit (largest 78 MB). Our **single
   amalgamation `.a` is 461 MB → too big to commit** → either match the split layout or change
   hosting (LFS/release assets), which the repo doesn't currently use.
5. **Building DuckDB for musl** (full CMake with all extensions) is a heavy build and may need
   musl-specific tweaks (e.g. jemalloc is often disabled on musl).

## 4. How this repo works (recon findings — exact)

- **DuckDB version:** `v1.5.4` (in `Makefile` `DUCKDB_VERSION` and `go.mod`).
- **Libs are fetched, not built:** `Makefile` `fetch.static.libs` runs
  `curl -OL https://github.com/duckdb/duckdb/releases/download/v1.5.4/<FILENAME>.zip`,
  unzips into `lib/<platform>/`. `.github/workflows/fetch.yml` (manual `workflow_dispatch`)
  does this for all platforms with filenames like `static-libs-linux-amd64`,
  `static-libs-linux-arm64`, `static-libs-osx-arm64`, `static-libs-windows-mingw`, then
  **commits the `.a` files to git** (`git-auto-commit-action`).
- **Libs are committed to git, no LFS** (`.gitignore` only has `.idea/.DS_Store/go.work*`).
  Each `lib/<platform>/` holds the **split** set: `libduckdb_static.a` (core; 78 MB on
  linux-amd64) + ~20 component/extension `.a` (icu 12 MB, parquet 8 MB, json 4 MB, jemalloc,
  re2, zstd, fmt, pg_query, …) + `duckdb.h`. linux builds include `libduckdb_jemalloc.a`;
  darwin/windows don't.
- **Each `lib/<platform>/` is its own Go module:**
  `module github.com/duckdb/duckdb-go-bindings/lib/linux-amd64` (`go 1.24`), with a single
  `prebuilt.go`:
  ```go
  //go:build linux && amd64
  package duckdb_go_bindings_platform
  /*
  #cgo CPPFLAGS: -I${SRCDIR} -DDUCKDB_STATIC_BUILD
  #cgo LDFLAGS: -rdynamic -lduckdb_static -lduckdb_generated_extension_loader -lautocomplete_extension -lcore_functions_extension -licu_extension -ljson_extension -lparquet_extension -ltpcds_extension -ltpch_extension -lduckdb_fastpforlib -lduckdb_fmt -lduckdb_fsst -lduckdb_hyperloglog -lduckdb_mbedtls -lduckdb_miniz -lduckdb_pg_query -lduckdb_re2 -lduckdb_skiplistlib -lduckdb_utf8proc -lduckdb_yyjson -lduckdb_zstd -lstdc++ -lm -ldl -L${SRCDIR}
  #include <duckdb.h>
  */
  import "C"
  ```
  (Note `-lstdc++` and the per-extension `-l...` list; `linux-amd64` also implicitly needs
  `-lduckdb_jemalloc` — confirm whether it's in the list or pulled transitively.)
- **Selection in the main module** (`prebuilt_linux_amd64.go`):
  ```go
  //go:build !duckdb_use_lib && !duckdb_use_static_lib && linux && amd64
  package duckdb_go_bindings
  import _ "github.com/duckdb/duckdb-go-bindings/lib/linux-amd64"
  ```
  Plus `cgo.go` (default) which `-I${SRCDIR}/include` and imports `.../include` for `duckdb.h`.
  Build tags: default (prebuilt), `duckdb_use_static_lib` (BYO `.a`), `duckdb_use_lib` (shared).

## 5. Proposed design (mirror the existing layout)

1. **New per-platform modules:** `lib/linux-amd64-musl/` and `lib/linux-arm64-musl/`, each a Go
   module `.../lib/linux-<arch>-musl` containing the musl `.a` set + `duckdb.h` + a `prebuilt.go`
   with `//go:build linux && <arch> && musl` and the matching `#cgo LDFLAGS`.
2. **New selectors in the main module:** `prebuilt_linux_amd64_musl.go` /
   `prebuilt_linux_arm64_musl.go` with
   `//go:build !duckdb_use_lib && !duckdb_use_static_lib && linux && <arch> && musl` importing the
   musl module; **and edit the existing** `prebuilt_linux_<arch>.go` to add `&& !musl` so glibc and
   musl are mutually exclusive.
3. **Consumer opt-in:** `go build -tags musl …` (document clearly — Go can't auto-detect musl).
4. **CI to produce the musl libs** (see §6) + commit them (mirroring `fetch.yml`), or a
   `build.musl.libs` Makefile target.

## 6. The build: two approaches — recommendation

**Recommended for the bindings: build DuckDB's CMake natively inside Alpine (gcc/musl/libstdc++).**
Rationale: it reproduces DuckDB's **split** lib set (so the new `prebuilt.go` can reuse the
existing `-l...` list incl. `-lstdc++`), each `.a` stays <100 MB (git-committable), and the
runtime is **libstdc++** — which matches the existing libs *and* what Alpine consumers get with
Alpine's `g++`/`libstdc++` packages. Cost: a full DuckDB+extensions CMake build in an Alpine
container (heavy; arm64 via an Alpine arm64 runner or emulation), and musl tweaks (likely
disable jemalloc; confirm DuckDB's static-libs CMake flags from `duckdb/duckdb` CI).

**Alternative (our proven tool, but worse fit here): `zig cc` cross-compile.** Great for
cross-from-Mac and fully-static self-contained binaries (this is what the lab + plugin PR use),
but: it produces **libc++** (Alpine consumers would need libc++ available, or must build with
zig too), and the simple amalgamation route yields one **461 MB** `.a` (over the git limit). To
match the split layout you'd drive DuckDB's CMake with `CC="zig cc -target …-musl"` /
`CXX="zig c++ …"` anyway. Keep zig as the feasibility proof / fallback, not the primary path
for prebuilt libs.

> Decision needed from maintainers (in #72): native-Alpine-gcc vs zig; libstdc++ vs libc++;
> the `-tags musl` mechanism; and whether libs stay git-committed (favors split) or move to
> LFS/release assets (would allow the single amalgamation).

## 7. Step-by-step plan (for the fresh chat)

0. **Confirm approach on #72** (don't build blind). Link the comment + this analysis.
1. **Fork** `duckdb/duckdb-go-bindings` → `samjewell/…`; branch `sj/prebuilt-musl-libs`.
2. **Find DuckDB's static-libs build recipe**: in `duckdb/duckdb` (tag `v1.5.4`), locate how
   `static-libs-linux-*.zip` is produced (CMake flags / CI). That's the spec to reproduce for musl.
3. **Build the musl split libs** for `x86_64` and `aarch64`:
   - Primary: inside `alpine` containers (`apk add g++ cmake make git python3 …`), build DuckDB
     v1.5.4 with the static-libs flags; collect `libduckdb_static.a` + extension `.a` + `duckdb.h`.
     arm64: native Alpine arm64 runner if available, else `--platform linux/arm64` (emulated).
   - Sanity floor (already proven, reuse if going the zig route): the lab's amalgamation `.a`.
   - Memory note: the heavy compile may OOM small runners — add swap (the plugin PR adds ~13 G;
     amd64 was fine, aarch64 needed it).
4. **Populate** `lib/linux-amd64-musl/` and `lib/linux-arm64-musl/` (new modules + `prebuilt.go`
   with `&& musl` tag and the `-l...` list; verify each `.a` < 100 MB).
5. **Wire selection**: add `prebuilt_linux_<arch>_musl.go`; add `&& !musl` to existing
   `prebuilt_linux_<arch>.go`.
6. **Test on Alpine**: build a tiny consumer (or the repo's `run_tests.yml` matrix) with
   `-tags musl` inside Alpine and run a `SELECT` (mirror the lab's `stage6-duckdb-run/`).
7. **CI**: add a workflow/Makefile target that builds + commits the musl libs (mirror `fetch.yml`),
   plus a musl test job. CI is **free on public repos** (incl. macOS/Windows standard runners).
8. **PR** (draft): link #72, the reference plugin PR #94, and the lab repo. List the open
   questions from §6 so maintainers can steer.
9. **Remove this planning doc before the PR.** This file is parked on the
   `sj/prebuilt-musl-libs` branch (on the `fork` remote) only so the work can be picked up
   later — it is **not** part of the contribution. Once the real changes are underway, run
   `git rm MUSL-PR-PLAN.md` and commit, so the doc never appears in the PR diff.

## 8. Reusable facts, commands & gotchas (the context bank)

- **DuckDB version to match:** `v1.5.4` (bindings `v0.10504.0` ↔ `duckdb-go/v2 v2.10504.0`).
- **Amalgamation (if using the zig route):**
  `https://github.com/duckdb/duckdb/releases/download/v1.5.4/libduckdb-src.zip`
  → `duckdb.cpp` (~25 MB single TU), `duckdb.hpp`, `duckdb.h`.
- **Proven zig musl recipe (single `.a`, libc++):**
  ```sh
  zig c++ -target aarch64-linux-musl -std=c++11 -O2 -DNDEBUG -fPIC -w -c duckdb.cpp -o duckdb.o
  zig ar rcs libduckdb.a duckdb.o
  # link a Go consumer (static):
  CGO_ENABLED=1 GOOS=linux GOARCH=arm64 \
    CC="zig cc -target aarch64-linux-musl" CXX="zig c++ -target aarch64-linux-musl" \
    CGO_LDFLAGS="-L<dir> -lduckdb -lc++ -lc++abi -lm" \
    go build -tags duckdb_use_static_lib -ldflags '-linkmode external -extldflags "-static"' ...
  ```
- **Zig pin:** 0.16.0; CI tarball `https://ziglang.org/download/0.16.0/zig-x86_64-linux-0.16.0.tar.xz`
  (note the `zig-<arch>-<os>-<ver>` naming; the old `zig-<os>-<arch>` 404s). `mlugg/setup-zig` is
  now `@v2` (the `@v1` we first tried fails).
- **Zig `-O` gotcha:** `zig cc` collapses `-O1/-O2/-O3` → one `-O2`-equivalent (ReleaseFast →
  clang `-O2`). Harmless here (DuckDB is fine at `-O2`) but means a zig-built lib is `-O2`.
  Reported: `ziglang/zig#16704`.
- **CI memory:** the aarch64 amalgamation compile OOM-kills a free runner; add swap
  (`swapoff -a; rm -f /swapfile; fallocate -l 13G /swapfile; mkswap; swapon`), arm64-only.
- **GitHub Actions billing:** free for **public** repos on standard runners (Linux/Windows/macOS).
  No credits needed. Test by pushing to your public fork, or `act` locally (Linux jobs only).
- **Git limit:** 100 MB/file hard limit → split libs OK; single amalgamation (461 MB) is not.
- **musl jemalloc:** DuckDB on musl typically disables jemalloc — the musl lib set may omit
  `libduckdb_jemalloc.a` (adjust the `-l` list accordingly).
- **C++ runtime:** existing libs → `-lstdc++` (gcc). zig libs → `-lc++ -lc++abi`. Pick per §6.
