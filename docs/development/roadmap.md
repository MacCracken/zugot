# Zugot Roadmap

> Consolidated list of open work items across zugot's recipe tree.
> Not a feature backlog — a snapshot of drift, TODOs, and process gaps surfaced during the current audit pass.
>
> **Last updated:** 2026-12-10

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

## P1 · First-party recipes — open after the 2026-12-10 release sync

### takumi 1.1.3 cannot unpack a bare binary (29 recipes)

takumi treats every source as a tar archive, so a release asset that is the program itself fails with
`build: source extract failed` (seen on shakti). The recipes below are right for what upstream ships and
wait for takumi to accept a single file: `agnos-kernel` and `kybernet` (base and marketplace), `aegis`,
`aethersafha`, `agnosai`, `agnostic`, `ai-hwaccel`, `argonaut`, `ark`, `bote`, `daimon`, `hoosh`,
`marketplace/ifran`, `jalwa`, `phylax`, the six `secureyeoman*`, `shakti`, `stiva`, `takumi`, and
`base/`'s `commandress`, `sit` and `kii`.

### Builds that need a network

takumi gives build steps none, and `cyrius deps` clones git deps. `base/bazaar` and `ai/ifran` still
compile such a project and cannot finish in the sandbox. Upstream could release a prebuilt
`bazaar-validate`.

### `github_release` is not pinned to the version

takumi resolves it through GitHub's "latest release". A recipe in this form fails its hash check as soon as
upstream releases again, and cannot see a pre-release at all, which is why shakti uses a pinned `url`.

### `release_asset = "source"` names no real asset (15 recipes)

`aethersafta`, `badal`, `brahmanda`, `dravya`, `falak`, `hisab-mimamsa`, `jyotish`, `kana`, `khanij`,
`muharrir`, `pavan`, `raasta`, `sutra-community`, `tara`, `vanaspati`. All are at their latest release, and
their `sha256` matches GitHub's tag archive, but takumi finds no asset called `source`. The archive URL works
(`bhava`, `kiran`). jyotish's archive also holds an absolute symlink, which takumi refuses.

### agnova still asks for `agnosys`

`marketplace/agnosys` became `marketplace/agnodrm` on 2026-12-10, following upstream. agnova 0.7.2's
`default_packages` names `agnosys`, so its package list has one entry that no longer resolves. The fix is
upstream, in agnova: the device library is compiled into its consumers, so the entry can probably just go.

### The recipes package Linux builds, and the image needs AGNOS ones

Of the image's tools only `kriya`, `kii`, `owl` and the kernel release an AGNOS binary. A recipe has no field
for the target system, so `ark` or takumi cannot choose one. The eight new `base/` recipes state their target in
the header.

### `build-order.txt` omits 51 base recipes

Four are first-party: `agnos-kernel`, `cyim`, `kybernet` and `owl`. The file needs a pass against `base/`.

### Empty `sha256` (5 recipes)

- No release yet: `abacus`, `salai`, `seema`, `tanur`.
- `edge/agnos-edge-agent.cyml`: the pinned asset answers 404, and no later agnosticos release has one.

### Dependencies with no recipe

`dav1d` (tazama), `libayatana-appindicator` (photisnadi), `wasmtime` (optional, agnosai's WASM tools).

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

Delivered as `scripts/validate_recipes.py` + `.github/workflows/validate-recipes.yml`. The script checks four classes of problem:
1. TOML/CYML parse errors (via stdlib `tomllib` — catches invalid backslash escapes like `\.` that the lax Cyrius parser accepts; **covers the "TOML-compatible parsing" item below too**)
2. Filename ≠ `[package].name` mismatches
3. Empty `sha256` without a `# TODO` comment
4. Unresolved deps in `[depends].runtime` / `[depends].build`

Usage:
```sh
scripts/validate_recipes.py                            # zugot-only
scripts/validate_recipes.py --check-against ../bazaar  # cross-check bazaar
```

First run against the current zugot tree surfaced **151 legitimate issues** — see "Follow-ups surfaced by the validator" below.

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
