# Zugot Roadmap

> Consolidated list of open work items across zugot's recipe tree.
> Not a feature backlog — a snapshot of drift, TODOs, and process gaps surfaced during the current audit pass.
>
> **Last updated:** 2026-12-24

## Legend

- **Priority 1** — blocks downstream builds or has known incorrect state
- **Priority 2** — stale or out-of-convention, should update but won't break
- **Priority 3** — tooling/process work

---

## P1 · Broken / stale recipes needing coordinated work

### ✅ `base/cyrius.cyml` — resolved 2026-04-17

Rewritten: 0.9.0 → **5.2.0**, switched from `release_asset = "cc2"` pattern to direct `url` pointing at the pre-built `cyrius-5.2.0-x86_64-linux.tar.gz` release tarball, SHA256 populated. Install now copies the full toolchain (`cc5`, `cyrius`, `cyrc`, `cyrfmt`, `cyrlint`, `cyrdoc`, `ark`, helper scripts, stdlib) from the pre-built tarball — no bootstrap-from-source needed for distribution builds.

Downstream `make = "... | cc2 > ..."` references in `kybernet` and `agnos-kernel` updated to `cc5`.

### ✅ `base/kybernet.cyml` — resolved 2026-04-17

Bumped 0.9.0 → **1.0.1**. Switched from `release_asset = "kybernet-x86_64"` (pre-built binary) to building from the `kybernet-1.0.1-src.tar.gz` release tarball via `cc5`. SHA256 populated.

### ✅ `base/agnos-kernel.cyml` — resolved 2026-04-17

Bumped 1.0.0 → **1.22.0**. Kept recipe name `agnos-kernel` (it's the kernel component of the broader AGNOS OS) but clarified in header comment that `MacCracken/agnos` is the upstream repo. Switched from `release_asset` → source tarball URL (`agnos-1.22.0-src.tar.gz`), SHA256 populated. Build uses `cc5` (was `cc2`).

### ✅ `base/gvisor.cyml` — resolved 2026-04-17

Pinned from `version = "latest"` to **20260413.0** (gVisor's weekly date-based release). URL now points at `/release/20260413/x86_64/runsc` instead of `/release/latest/...` — SHA256 will no longer drift silently. Bump deliberately; re-verify SHA when advancing to a newer date.

---

## ✅ P1 · Bazaar cross-ref — SHA population backlog — resolved 2026-04-17

### Base / desktop

| recipe | status | notes |
|---|---|---|
| `browser/chromium.cyml` | ✅ resolved 2026-04-17 | 5.3GB tarball downloaded + SHA256 verified (`8430437c...`); took 3.5 min on this host |
| `base/boost.cyml` | ✅ resolved 2026-04-17 | 51MB tarball fetched, SHA256 populated |
| `desktops/luajit.cyml` | ✅ resolved 2026-04-17 | pinned to commit `18b087cd` (v2.1 branch snapshot 2026-04-17) |
| `base/gn.cyml` | ✅ resolved 2026-04-17 | pinned to commit `ab5eb178` (main-branch head 2026-04-17); googlesource archive requires `Accept: application/x-gzip` header |

### Marketplace

Most `marketplace/*.cyml` recipes have `sha256 = ""` with a `# TODO` comment. Convention is that SHAs are populated from the release asset at build time, not in the recipe source. See `CHANGELOG.md` for the 39 marketplace recipes bumped in the current pass; SHAs for those populate at first build.

---

## P2 · Recipes needing upstream transition handling — ✅ resolved 2026-04-17

All four transitions applied:

| recipe | change | notes |
|---|---|---|
| `base/libcap-ng.cyml` | 0.8.5 → **0.9.3** | switched to GitHub archive URL (redhat mirror is stuck); added `autogen.sh` pre_build + `autoconf`/`automake`/`libtool` build deps. SHA256 verified. |
| `desktops/nvidia-driver.cyml` | 570.133.07 → **595.58.03** | production-stable channel chosen; SHA256 verified from download.nvidia.com |
| `desktops/zathura.cyml` | 0.5.14 → **2026.03.27** | upstream switched from semver to date-based versioning; version + URL + SHA updated |
| `desktops/girara.cyml` | 0.4.5 → **2026.02.04** | same date-based transition |

---

## P1 · First-party recipes — after the 2026-12-10 release sync

Where they stand at zugot 1.0.9: 123 first-party recipes name a release that exists, and every file was downloaded and
matches its `sha256`. **105 build with takumi 1.1.6 and install with ark 1.5.4.** With takumi 1.1.5 and ark 1.5.3, 79 built
and 74 of those installed. The sections below say why, and what stops the other 18.

### ✅ takumi could not unpack, and ark could not install, more than 16 MiB — resolved 2026-12-10

Both said their limit was 256 MiB, but the decompressor they share (sankoch) stops at 16 MiB of output unless the
caller asks for more. takumi 1.1.5 fails with `source extract failed … damaged, truncated or too large`, and
ark 1.5.3 with `package read or verification failed`. Measured on ark: a package holding 16,777,216 bytes
installs, and one byte more is refused.

- **takumi, 27 recipes:** `base/cyrius` and `marketplace/cyrius`, `ai/ifran`, and in `marketplace/` `aequi`,
  `bijli`, `delta`, `dhvani`, `hisab`, `impetus`, `kimiya`, `nazar`, `nidhi`, `photisnadi`, `prakash`,
  `pravash`, `rahd`, `sangha`, `selah`, `shabda`, `shabdakosh`, `shruti`, `soorat`, `sutra`, `tanmatra`,
  `tazama`, `ushma` and `vidhana`.
- **ark, 5 packages that takumi does build:** `secureyeoman`, `secureyeoman-agent`, `secureyeoman-lite`,
  `secureyeoman-primary` and `secureyeoman-sqlite` (84 to 138 MB unpacked).
- ⚠ **It is not only ours.** 59 of the 155 archives that `base/` uses are past 16 MiB. `bash`, `binutils` and
  `coreutils` were tried, and fail the same way.

Fixed in takumi 1.1.6 and ark 1.5.4. Both tools' own limit went from 256 to 2000 MiB, which 8 more `base/` sources need.
With them:

- 26 of the 27 build and install. `ai/ifran` unpacks, but needs a network.
- The five `secureyeoman` packages install.
- `linux`, `gcc`, `glibc`, `binutils`, `boost`, `nodejs`, `linux-firmware` and `amd-ucode` unpack, every file checked.
  Of these only `glibc` has been built.
- `rust` (3,865 MiB at 1.100.1) and `llvm` (2,062 MiB) are still over the limit.
- `bash` and `coreutils` build.

### ✅ takumi's `pie` flag broke shared libraries, and its sandbox refused some hard links — resolved 2026-12-10

Fixed in takumi 1.1.6. takumi 1.1.5:

- turns `pie` into `-pie` in `LDFLAGS` for every link. After `-shared` it makes the linker look for a `main()`, so a
  package that links a library with plain `LDFLAGS` fails with "undefined reference to `main'". libtool drops the
  flag; CMake, Python and hand-written Makefiles do not. 410 recipes set it. takumi 1.1.6 leaves it out when gcc
  makes PIE programs by default, as `base/gcc` does.
- answers "Invalid cross-device link" to a hard link from one directory to another.

Tried on 52 `base/` libraries. 22 built with takumi 1.1.5, and **39 with 1.1.6**, every program in them
position-independent: `brotli`, `c-ares`, `lvm2`, `mimalloc`, `nspr`, `openssl`, `python` and `e2fsprogs` are the ones these
two faults stopped. The other 9 could not be fetched the first time. Tests were left out; with them, `libcap` fails on
takumi 1.1.5 as well.

`coreutils` and `libaio` do not set `pie`, so that takumi 1.1.5 can build them. They also build with it on 1.1.6.

### ✅ `base/` libraries that did not build — resolved 2026-12-10

`glibc`, `bzip2`, `gmp`, `json-c`, `dbus`, `linux-pam`, `util-linux`, `libcap`, `kmod`, `libpsl`, `p11-kit` and `nss`, and the `meson`
and `gyp` that five of them need. The causes are in the CHANGELOG. All but `bzip2`, `gyp` and `kmod` need takumi 1.1.6.
What they leave open:

- **System users.** No recipe makes `messagebus`, so `dbus-daemon --system` does not start, and its launch helper should be
  `root:messagebus` mode 4750. A `.ark` records modes but no owner, so ark would have to set it.
- `unix_chkpwd` is not setuid. Programs that run as root do not need it. A screen locker would.
- `/etc/pki/anchors`, which `p11-kit` reads, is empty: the `ca-certificates` recipes install one bundle for OpenSSL.
- `nss` installs no `nss.pc`, so a package that looks for it with pkg-config will not find it.

### Seven `browser/` recipes still do not build

They named patch files that nobody had written (`agnos-defaults.patch`, `wayland-primary.patch`, `wayland-ozone.patch`). The
names are gone: the recipes' own configuration, preference files and launchers already choose Wayland and AGNOS's
defaults. Tried after that with takumi 1.1.6, they stop here:

- **Too large: `firefox`, `librewolf` and `chromium`.** See "Packages over 2 GB".
- **A network: `midori`**, for `npm install`.
- **The wrong source: `zen` and `brave`.** Their archives hold the project's scripts and changes, which fetch the source of
  Firefox or Chromium, and a build has no network. `zen` has no `./mach`, and `brave` no `npm run build`.
- `falkon` was not tried to the end: it needs Qt WebEngine, which the host does not have. ⚠ Its `install` step writes the
  launcher over the program, at `/usr/bin/falkon`, and the launcher starts `/usr/lib/falkon/falkon`, which nothing puts there.

### Twelve `ai/` recipes use pip

`pip install .` fetches `setuptools`, and takumi gives build steps no network. No recipe provides it. A `python-setuptools`
recipe (and `wheel`, or `--no-build-isolation`) would be the first step. They are `cython`, `huggingface-hub-cli`,
`jupyter-server`, `pycups`, `pycurl`, `python-numpy`, `python-pandas`, `python-pytorch`, `python-safetensors`, `python-scipy`,
`python-transformers` and `vllm`.

### `xmlto` cannot validate

It checks a document against the DocBook DTD by default, and no recipe ships one, so it needs `--skip-validation`.
A `docbook-xml` recipe, with its own entries in `/etc/xml/catalog`, would fix it.

### ✅ Three base sources could not be verified — resolved 2026-12-10

- `libaio` and `xmlto`: pagure.io closed. Now from Codeberg, and from Fedora's permanent store.
- `gn`: googlesource never serves the same bytes twice. Now from Fedora's permanent store, checked against upstream.

### Builds that need a network (12 recipes, and `ai/ifran`)

takumi gives build steps none.

- `cyrius deps` clones git deps: `base/bazaar`, and `ai/ifran` once its source unpacks. Upstream could release a
  prebuilt `bazaar-validate`.
- `cargo build` fetches crates: `aethersafta`, `kiran`, `muharrir`, `raasta` and `salai`. All but `kiran` and `salai` only install
  their own source, so they may not need the `cargo build` at all.
- `cargo build` also fetches crates for the third-party Rust programs: `cbindgen`, `greetd`, `helix`, `tuigreet` and `yazi`.
- `base/rust` downloads the Rust 1.99.0 that it starts from.
- The ports to Cyrius took the others off this list: a port's release carries its bundles, and the recipe installs them.

### ✅ `base/rust` was older than three recipes need — resolved 2026-12-24

`base/rust` is 1.100.1. `muharrir` 0.24.0, `raasta` 1.1.0 and `salai` 0.5.0 need 1.100, and compile with it, as do `greetd`, `cbindgen`, `tuigreet`, `yazi` and `helix`.
takumi cannot build `rust` itself: see the size limit and the network list.

### ✅ Builds that pin an older cyrius (25 recipes) — resolved 2026-12-24

A release builds only with the version that its `cyrius.cyml` pins: any other stops with "cyrius binary is not installed". `cyrius` is at 6.8.2, and
three packages put older versions beside it. All 24 recipes that need no network build with them (takumi 1.1.6):

| Package | Listed under `build` by |
|---|---|
| `base/cyrius-6.7.18` | 20: `base/bazaar` (needs a network besides), and in marketplace `agnodrm`, `agnoshi`, `agnostik`, `agnova`, `bijli`, `bodh`, `gnoboot`, `itihas`, `jantu`, `jivanu`, `majra`, `mastishk`, `mneme`, `pramana`, `ranga`, `sangha`, `sharira`, `soorat` and `tanmatra` |
| `base/cyrius-6.7.24` | 4: `ai/ifran` (needs a network besides), `base/kriya`, `abaco`, `hisab` |
| `base/cyrius-6.8.0` | 1: `yukti` |

`patra` pins 6.8.2 and needs none of them.

- When `cyrius` moves again, a recipe that runs it needs either a release that pins the new version, or a package like these for the old.
- A package goes when no recipe lists it.
- A library can do without: its release carries the bundles, and the recipe installs them. `sigil` does so since 3.16.1, which pins 6.8.1.

### One recipe that needs work of its own

- `sutra-community`: builds and installs, but the package holds only a README. The recipe copies `modules/`,
  and upstream keeps its modules in `crates/`, as Rust.

### ✅ takumi could not unpack a bare binary (29 recipes) — resolved 2026-12-10

takumi 1.1.4 accepts a source that is one plain file, and 1.1.5 records file modes in the package. All 29 were
built with 1.1.5, in its sandbox, and installed into scratch roots with ark 1.5.3. 29 build and 24 install, each
the same bytes as the release. The programs are mode 0755, shakti 4755 and the kernel images 0644.

- `shakti` needs `--allow-setuid`, or a trusted signature: ark 1.5.3 refuses an unsigned setuid file, and
  nothing signs these packages yet.
- The other five are the `secureyeoman*` packages above.
- ⚠ takumi's packages are now `.ark` format 2, which ark 1.5.2 and earlier cannot read.

### ✅ `github_release` was not pinned to the version — resolved 2026-12-10

All 103 recipes that used it now name their release file by `url`, and the validator rejects the old form for a
released package ([ADR 0006](../adr/0006-pinned-first-party-sources.md)). This also fixed the 15 recipes with
`release_asset = "source"`, which matched no file: they use GitHub's tag archive.

### ✅ agnova still asked for `agnosys` — resolved 2026-12-10

agnova 0.7.3 drops the entry, and tests that every package it names is a zugot recipe.

### The recipes package Linux builds, and the image needs AGNOS ones

Of the image's tools only `kriya`, `kii`, `owl` and the kernel release an AGNOS binary. A recipe has no field
for the target system, so `ark` or takumi cannot choose one. The eight new `base/` recipes state their target in
the header.

### `build-order.txt` omits 51 base recipes

Four are first-party: `agnos-kernel`, `cyim`, `kybernet` and `owl`. The file needs a pass against `base/`.

### Empty `sha256` (4 recipes)

- No release yet: `abacus`, `seema`, `tanur`. `salai` has tags and no release, and uses its tag archive since 2026-12-24.
- `edge/agnos-edge-agent.cyml`: the pinned asset answers 404, and no later agnosticos release has one.

### Dependencies with no recipe

`dav1d` (tazama), `libayatana-appindicator` (photisnadi), `wasmtime` (optional, agnosai's WASM tools).

---

## P1 · Packages over 2 GB

takumi and ark stop at 2000 MiB, because both hold a whole source or package in memory. AGNOS wants large external packages
for the long term, browsers and compilers first, so both have to work in pieces. This is the plan for all the
repositories; each has its own part in its roadmap.

**What waits for it.** All 404 external sources were checked on 2026-12-10, with the unpacked size of each one over 120 MiB:

| Recipe | Download, MiB | Unpacked, MiB | Format |
|---|---|---|---|
| `browser/chromium` | 5,429 | 24,104 | xz |
| `ai/nvidia-cuda-toolkit` | 5,133 | (one file) | `.run` |
| `browser/librewolf` | 1,037 | 3,978 | gzip |
| `desktops/qt6-webengine` (`falkon` needs it) | 552 | 3,945 | xz |
| `browser/firefox` | 761 | 3,873 | xz |
| `base/rust` (1.100.1, 2026-12-24) | 251 | 3,865 | xz |
| `desktops/noto-fonts` | (not given) | 2,068 | gzip |
| `base/llvm` | 159 | 2,062 | xz |

`ai/python-pytorch` (1,964), `base/amd-ucode` and `base/linux-firmware` (1,817 each) are just under, and will pass it in some
later version.

**The steps, in order:**

1. **agnos: write files over 4 MiB.** On agnos the limit is not 2 GB: its ext2 writer stops at 4,243,456 bytes a file,
   so most packages cannot be installed there at all, and replacing a larger file loses its space. Measured, and filed
   as agnos `docs/development/issues/2026-12-10-ext2-writer-stops-at-4-mib-and-cannot-free-larger-files.md`. Building
   and installing on Linux does not wait for it.
2. **takumi: gzip sources and plain files in pieces.** Needs nothing from another repo. Unlocks `librewolf`, `noto-fonts` and
   `nvidia-cuda-toolkit`. With it: a build folder that is not in `/tmp`, and more than an hour for a step that asks.
3. **sankoch 2.10.4: xz in pieces**, then takumi uses it. Unlocks the other five.
4. **sankoch 2.10.6: a compressor that hands out its output.** takumi needs it to write a package over 2000 MiB.
5. **cyrius: carry that sankoch.** ark, mela and agnova get theirs from cyrius, which carries 2.8.9. Not filed there yet.
6. **ark: read packages in pieces.** ⚠ Released before step 7, or the packages cannot be installed.
7. **takumi: write packages in pieces.** The `.ark` format does not change: its sizes are 64-bit.
8. **mela: downloads over 100 MiB.** ark downloads through it. **agnova: base archives in pieces.**

Steps 2 and 3 are what the recipes need. Steps 4 to 7 are for packages that are themselves over 2000 MiB, and of these
eight only `nvidia-cuda-toolkit` certainly is. When a step lands, build the recipes it unlocks: none of the eight has ever been
built with takumi, so expect faults of their own.

---

## P2 · Security — CVE audit follow-ups (from docs/audit/2026-04-17.md)

Seven packages have **unpatched-upstream** CVEs; we're already at the latest and must monitor for fixes. Re-audit scheduled ~2026-05-15.

| package | pinned | CVE | CVSS | status |
|---|---|---|---|---|
| `base/sudo.cyml` | 1.9.17p2 | CVE-2026-35535 | 7.4 | monitor 1.9.17p3 |
| `base/glibc.cyml` | 2.43 | CVE-2026-4046 | 7.5 | monitor 2.44 or apply IBM1390/1399 charset-removal mitigation |
| `desktops/libtiff.cyml` | 4.7.1 | CVE-2025-61144 + CVE-2025-61143 | 7.3 | monitor 4.7.2 |
| `base/binutils.cyml` | 2.46.0 | CVE-2026-4647 + CVE-2025-1147/1148/11839 | mixed | consider RHSA-2026:0108/2627 backports |
| `desktops/gstreamer.cyml` + plugins-base/good | 1.28.2 | CVE-2026-5056 | 7.8 (local) | monitor 1.28.3 |
| `base/libarchive.cyml` | 3.8.7 | CVE-2026-4111 | medium | monitor 3.8.8+ |
| `desktops/libxslt.cyml` | 1.1.45 | CVE-2025-11731 + 7424/7425/10911 | mixed | evaluate alternatives — project under-maintained |

One uncertain:
- `base/nss.cyml` 3.122.1 — CVE-2026-2781, CVE-2026-4727 status unclear until Mozilla publishes NSS 3.122.x release notes.

✅ **Resolved in audit:** `base/gnupg.cyml` 2.4.9 → 2.5.18 (CVE-2026-24881, CVSS 9.8 — CMS EnvelopedData RCE; 2.4.x branch EOL, fix only in 2.5.x).

## ✅ P2 · Cyrius back-compat symlinks — resolved 2026-12-10

Dropped `cc5 → cycc` and `cyrc → cybs` at the 6.7.18 bump. Upstream's installer dropped them at 6.1.0, and no
zugot recipe calls either name.

## P3 · Tooling / process

### ✅ Validator + CI — resolved 2026-04-17

Delivered as `scripts/validate_recipes.py` + `.github/workflows/validate-recipes.yml`. The script checks five classes of problem:
1. TOML/CYML parse errors (via stdlib `tomllib` — catches invalid backslash escapes like `\.` that the lax Cyrius parser accepts; **covers the "TOML-compatible parsing" item below too**)
2. Filename ≠ `[package].name` mismatches
3. Empty `sha256` without a `# TODO` comment
4. Unresolved deps in `[depends].runtime` / `[depends].build`
5. A released first-party source that is not pinned to its version (added 2026-12-10)

Usage:
```sh
scripts/validate_recipes.py                            # zugot-only
scripts/validate_recipes.py --check-against ../bazaar  # cross-check bazaar
```

First run against the current zugot tree surfaced **151 legitimate issues** — see "Follow-ups surfaced by the validator" below.

### ✅ CI checks `dist/zugot.cyr` with an old toolchain — resolved 2026-12-22

`validate-recipes.yml` pinned `CYRIUS_VERSION` 6.0.3 and says to move it with `base/cyrius.cyml`. Both are at 6.8.2 now, and
`cyrius lint dist/zugot.cyr` is clean there.

### Roadmap maintenance — ongoing

Keep this file updated as part of the work loop (CLAUDE.md §9: "update roadmap if applicable"). Close items inline with `✅ Resolved 2026-MM-DD` so the audit trail survives.

---

## ✅ Follow-ups surfaced by the validator — resolved 2026-04-17

First run of `scripts/validate_recipes.py` flagged 151 issues. All resolved in the same pass — validator now reports `OK: all recipes validate clean`.

### Naming convention renames (mass sweep)
- `python3` → `python` across 21 recipes (9 ai/, 7 browser/, 1 edge/, ~4 marketplace/)
- `libpipewire` → `pipewire` across 9 recipes (7 browser/, desktop/qt6-webengine, others)
- All `-dev` suffixes stripped from dep names (openssl-dev, zlib-dev, pam-dev, sqlite-dev, wayland-dev, etc.) — was 35+ occurrences in marketplace/ and elsewhere
- `pam` → `linux-pam`
- `freetype2` → `freetype`
- `postgresql` / `postgresql-dev` → `postgresql17`
- `systemd-libs` → `elogind`

### New recipes created (30 total)

Build tools & language runtimes:
- `base/brotli.cyml` 1.2.0
- `base/c-ares.cyml` 1.34.6
- `base/docbook-xsl.cyml` 1.79.2
- `base/gyp.cyml` 0.22.0
- `base/gn.cyml` 20260410 (rolling snapshot)
- `base/autoconf2.13.cyml` 2.13 (legacy, Firefox SpiderMonkey)
- `base/squashfs-tools.cyml` 4.7.5
- `base/bun.cyml` 1.3.12 (Zig-based JS runtime, binary distribution)
- `base/ruby.cyml` 3.4.9

Libraries:
- `base/libpsl.cyml` 0.21.5
- `base/libyaml.cyml` 0.2.5
- `base/mimalloc.cyml` 3.3.0
- `base/parted.cyml` 1.9.0
- `base/cbindgen.cyml` 0.29.2
- `desktops/at-spi2-core.cyml` 2.60.0
- `desktops/dbus-glib.cyml` 0.100.2
- `desktops/libgtop.cyml` 2.41.3
- `desktops/libsoup.cyml` 3.6.6
- `desktops/libxmlb.cyml` 0.3.26
- `desktops/libxdamage.cyml` 1.1.7
- `desktops/libxcomposite.cyml` 0.4.7
- `desktops/webkit2gtk-4.1.cyml` 2.52.3
- `desktops/extra-cmake-modules.cyml` 6.25.0

Meta-package aliases (zero-build, depend on their canonical package):
- `base/clang.cyml` → llvm
- `base/lld.cyml` → llvm
- `base/gfortran.cyml` → gcc
- `base/libuuid.cyml` → util-linux
- `base/libltdl.cyml` → libtool
- `desktops/libgbm.cyml` → mesa
- `desktops/libseat.cyml` → seatd
- `desktops/pipewire-jack.cyml` → pipewire

### Filename/package-name mismatches resolved via `git mv`
- `python/cpython-3.12.cyml` → `python3.12.cyml`
- `python/cpython-3.13.cyml` → `python3.13.cyml`
- `python/cpython-3.13-freethreaded.cyml` → `python3.13t.cyml`
- `python/cpython-3.14.cyml` → `python3.14.cyml`
- `database/pgvector-0.8.cyml` → `pgvector.cyml`
- `database/postgresql-17.cyml` → `postgresql17.cyml`
- `database/redis-7.cyml` → `redis7.cyml`
- `edge/kernel.cyml` → `kernel-edge.cyml`

Package-name adjustments (filename kept):
- `desktops/libsigcpp.cyml` — package renamed from `libsigc++` → `libsigcpp` (avoid `+` in names)
- `browser/zen.cyml` — package renamed from `zen-browser` → `zen`

---

## Sovereign-ark recipe portability (ark v2 path — M6, server-stage)

zugot's share of the **ark v2 sovereignty path** (self-host "build agnos on agnos").
Orchestration spine:
[`agnosticos/docs/development/planning/ark-v2-sovereignty-path.md`](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/ark-v2-sovereignty-path.md).
Server-stage; rides takumi's M5 native build executor (agnos has no `/bin/sh`).

- [ ] **Port `base/` recipes off the Debian `/bin/sh` multi-step build model** to a
      structured step model the agnos-native executor can run (or coordinate a sovereign
      step-interpreter with takumi). Drop `*-linux-amd64` GitHub-release-asset assumptions
      + Debian-upstream assumptions in the base set.
- [ ] **First proving ground = `marketplace/MacCracken/*`** (builds via `cyrius build` —
      sovereign by construction), then the `base/` toolchain (`build-order.txt`, 225-pkg topo).
- [ ] **Native repo/index format** — co-design with takumi: a signed index + content-addressed
      `.ark` (by root-hash) that ark/nous resolve against (the native-store format).

---

## Resolved this pass (2026-04-16)

Summary of what the current audit pass closed; kept here so the next roadmap refresh starts from accurate state:

- ✅ **CYML format conversion** — all 426 recipes renamed `.toml` → `.cyml`
- ✅ **Group rename** — `"desktop"` → `"desktops"` across 130 recipes
- ✅ **Bazaar cross-ref** — 91 → 0 unresolved deps across three passes; added 100+ new recipes (Qt 6 stack, GTK/GNOME ecosystem, XFCE, Hyprland, A/V codecs, C/C++ system libs, app-specific, meta-packages)
- ✅ **4 TOML parse errors** fixed (shadow, nss, noto-fonts, kernel)
- ✅ **Naming conventions** codified in CLAUDE.md (9 rules)
- ✅ **5 latent bugs** caught during base audit (fontconfig URL 404, zlib wrong SHA, binutils URL+SHA, pkgconf phantom version 3.0.0, util-linux wrong SHA)
- ✅ **Full recipe audit** across all 10+ categories (database, python, network, browser, ai, edge, sandbox, base, desktop, marketplace)
