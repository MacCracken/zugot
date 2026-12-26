# Changelog

All notable changes to zugot will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/) and
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- **`base/cyrius-6.7.18`** (`1411e773…`), **`base/cyrius-6.7.24`** (`dfb669a9…`) and **`base/cyrius-6.8.0`** (`cc63e1f6…`), as the releases' checksum files: each is that
  toolchain's folder, `/usr/lib/cyrius/versions/<version>`, and nothing else, for releases that pin it. `cyrius` reads a project's pin and hands over to
  the version it names. 20 recipes list 6.7.18 under `build`, 4 list 6.7.24 (`ifran`, `kriya`, `abaco`, `hisab`) and `yukti` lists 6.8.0. Only `patra` builds
  with `cyrius` alone.

### Changed — marketplace versions

Every SHA256 was computed from the downloaded file, and matches the release's checksum file unless the entry says otherwise.

- `abaco` 2.8.0 → **2.11.0** (`236eb105…`): built with cyrius 6.7.24. More functions in expressions, comparisons, logic, `if`, bit operators and integers in base 16, 8
  and 2; exact evaluation, with errors that say where. 2.9.1 is an audit's repairs.
- `aegis` 1.2.2 → **1.2.3** (`f0788459…`): ⚠ the x86_64 file that this recipe installed was aegis's fuzz harness, in every release from 0.5.0 to 1.2.2. From
  1.2.3 it is aegis itself (which still only starts, reports ready and ends: its run loop is on its roadmap).
- `aethersafha` 0.18.2 → **0.18.3** (`595b697a…`): a window whose client has gone says so in its title bar.
- `agnodrm` 1.8.1 → **1.9.0** (`91d67c29…`): lists connectors and render nodes, and a kernel command line with `rd.break` can no longer pass the bootloader
  check. A consumer needs cyrius 6.7.23.
- `agnos-kernel` 1.57.19 → **1.58.2** (`221512ca…`), here and in base: threads in user programs, files over 4 MiB on ext2 and ext4, FAT and exFAT files written in
  place, and a kernel that is tried once and falls back to the old one (`gnoboot` 0.10.0 is the other half). Built and tested in QEMU upstream, not on hardware.
- `agnosai` 2.6.1 → **2.9.1** (`f8015d0d…`). ⚠ It needs `hoosh` 3.0.1 or later. A crew request that it would misread is refused with a 422 since 2.8.4, where it
  ran as something else, and a tool no longer gets the server's secrets in its environment. A sandboxed tool whose confinement is refused says so at once; it
  could wait out its deadline when another thread allocated. majra 2.13.1 no longer frees some lists twice on cyrius 6.7.21 or newer. Looking for hardware no
  longer wakes a sleeping GPU.
- `agnoshi` 2.2.0 → **2.2.1** (`45a215cc…`): on AGNOS `cd` moves the kernel's working directory, so a program started later no longer runs in `/`, and agnsh's
  own files are created 0600. The recipe's sandbox opens `~/.local/state/agnoshi/`, where reports and checkpoints are since 2.0, and no longer `~/.agnoshi/`.
- `agnostic` 0.4.5 → **0.4.6** (`5a0eb72c…`): eight more tools.
- `agnostik` 2.0.0 → **2.0.1** (`20537241…`): seven decoder tables survive a caller that hands its heap back; a later decode read zeros or crashed.
- `agnova` 0.7.3 → **0.7.4** (`541c2157…`): installs compressed base archives of any size, and a file over 4 GiB is no longer cut short on the installed ext2
  root.
- `ai-hwaccel` 2.5.6 → **2.6.0** (`39d2f7b6…`): 18 accelerator families. The functions deprecated in 2.5.x are gone.
- `argonaut` 1.20.0 → **1.21.0** (`17b056f9…`): a record that the disk refuses no longer costs the whole audit log at the next boot. On a minimal board
  agnos-init runs before the console agnoshi.
- `ark` 1.5.4 → **1.5.5** (`a51967b9…`): a full disk no longer costs the package database, damaged packages are refused before anything is written, and large
  packages install several times faster. A marketplace manifest that is not valid JSON now makes `ark list` fail and name the file.
- `avatara` 2.17.0 → **2.17.1** (`6cc357d0…`): the collections it keeps stay valid after a caller takes its memory back, and a JSON integer outside i64 reads as
  the nearest f64 instead of refusing the document. The bundles need cyrius 6.7.21.
- `badal` 1.1.0 → **2.2.0** (`30d3bec7…`): the port from Rust to Cyrius, and two bridges, to ushma and pravash, each a bundle of its own. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `bhava` 2.1.0 → **3.1.3** (`c2b19577…`): the port from Rust to Cyrius, in f32 and f64, an audit's repairs, an agent store on patra, and seven bridges. Take one of
  `bhava.cyr`, `bhava-f64.cyr` and `bhava-dual.cyr`, never two. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `bijli` 2.0.1 → **2.1.0** (`dc722dab…`): the JSON writers print floats as serde_json does, an invalid operation gives the same quiet NaN on every target, and
  the AI client's deadline covers the name lookup and the TLS handshake. A consumer adds the stdlib leaf `float_text`.
- `bodh` 2.0.2 → **2.1.0** (`4b6cb2c1…`): `bdh_burnout_risk` and `bdh_asch_conformity` keep digits that a subtraction took. A consumer needs cyrius 6.7.23.
- `bote` 3.8.15 → **3.9.0** (`38e79974…`): an embedder can set the longest line, chunked request bodies are served, an ambiguous request head is refused, and on
  agnos the outbound requests keep nothing on the heap. Both bundles need cyrius 6.7.21.
- `brahmanda` 1.0.0 → **2.1.0** (`213dc51d…`): the port from Rust to Cyrius, the repairs of its audit, and two bridges, to falak and tara, each a
  bundle of its own. The recipe takes the release's own source tarball instead of GitHub's tag archive, and the SHA256 matches the release's
  checksum file. It installs the released bundles and builds nothing, like `kimiya` and `prakash`: regenerating them would clone hisab. So it
  needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `cyrius` 6.7.18 → **6.8.2** (`964cba1a…`), here and in base, and in the CI job that lints `dist/zugot.cyr`, which was still on 6.0.3. The release has a compiler
  for 64-bit RISC-V, `cycc_riscv64`, which the recipe also links into `/usr/bin`. **A release builds only with the cyrius that it pins**, so the recipes whose
  releases pin an older one need that version's package beside it: see Added.
- `dravya` 1.2.0 → **2.2.0** (`81450d9f…`): the port from Rust to Cyrius, and a bridge to ushma, a bundle of its own. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `falak` 1.0.0 → **2.1.1** (`527c78a3…`): the port from Rust to Cyrius, the repairs of its audit, and two bridges, to tara and impetus, each a bundle
  of its own. 2.1.1 repairs a heap overflow in a reused output buffer. The recipe takes the release's own source tarball
  instead of GitHub's tag archive, and the SHA256 matches the release's checksum file. It installs the released
  bundles and builds nothing: a build would work only while `cyrius` here is the version that falak pins, 6.7.24. So it needs no network, and
  leaves the roadmap's list of builds that need one.
- `garjan` 2.8.0 → **2.9.0** (`00df9a1b…`): running out of memory is an error the caller sees, an impact allocates nothing on the audio thread, and on aarch64
  fourteen synths move in the last bits (x86_64: none). A consumer needs cyrius 6.7.23 and moves naad, hisab and goonj in the same step.
- `ghurni` 2.8.0 → **2.8.1** (`d4f210de…`): a one-shot allocates its output once (17,792 bytes for 2,205 samples, from 65,432). Audio on x86_64 is the same to
  the bit; on aarch64 the last digits move at some sample rates. The repo now carries its LICENSE file.
- `gnoboot` 0.9.0 → **0.10.1** (`1c2c32c7…`, computed from GitHub's tag archive): tries a new kernel once, and goes back to the old one unless the new one
  confirms that it came up. Built here, `BOOTX64.EFI` is the same bytes as the released one. 0.10.1 is the same loader in 20,992 bytes instead of 27,648.
- `goonj` 2.3.2 → **2.4.0** (`93a39558…`): a sound ray that turns comes back down, where it ran on at its turning height for ever, and dry air absorbs.
- `hisab` 3.5.0 → **3.6.0** (`b51cd5fe…`): built with cyrius 6.7.24.
- `hisab-mimamsa` 1.0.1 → **2.0.1** (`66696f29…`): the port from Rust to Cyrius. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `hoosh` 2.12.3 → **3.0.2** (`6aab813b…`). ⚠ 3.0 refuses a config with a key it does not know, a web page that the config does not name, and an address that
  other machines reach unless `[auth]` says who may use it. `hoosh info -c <file>` checks a config without starting, and upstream's
  `docs/guides/upgrade-to-3.0.md` has every change. The sandbox allows `api.x.ai` now, the tag `whisper` becomes `speech`, and the package holds the notice of
  the CMU dictionary that the program carries. 3.0.2 asks once, not four times, when a quota is used up, a chat is too long or a key is wrong.
- `ifran` 2.5.1 → **2.5.2** (`9dbed00f…`), and `ai/ifran` with it (`9ff2b890…`): built with cyrius 6.7.24. A new `ifran.db` is
  readable only by its owner (`0600`, was `0644`), and `dataset validate` also fails a JSONL line that breaks after its
  first pair. Both SHA256s match the release's checksum file.
- `impetus` 2.0.0 → **2.1.0** (`b4d6c880…`): reads and writes JSON as serde_json does. It takes handles past the signed range, and refuses `1e400` in a
  field, `-0` in an integer field, raw control characters and bytes that are not UTF-8. A consumer needs cyrius 6.7.23.
- `itihas` 2.7.0 → **2.7.1** (`2e4d8bf0…`): the history tables survive `alloc_reset()`, where a later query crashed; `hoosh_post` works on AGNOS and Windows.
- `jantu` 2.0.2 → **2.2.0** (`2985b196…`): every module in f64 too, in the bundles `jantu-f64.cyr` and `jantu-dual.cyr`. Its stand-ins for the language are gone
  for the stdlib's, and every golden value keeps its bits. A JSON text of up to 2 GiB is read. A consumer needs cyrius 6.7.23.
- `jivanu` 2.0.3 → **2.1.0** (`0c1d0208…`): a population or species id reads up to 2^64 − 1, and `-0` reads as serde_json reads it. Its own copies of the
  correctly rounded functions and of the float printer are gone; every computed value is 2.0.3's.
- `jyotish` 1.0.0 → **2.1.0** (`6f1160cd…`): the port from Rust to Cyrius, and a bridge to falak, a bundle of its own. Its archive no longer holds the absolute
  symlink that takumi refused. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `kana` 1.1.0 → **2.1.1** (`ff529b35…`): the port from Rust to Cyrius, with a bundle each for threads, for daimon and hoosh, and for the bridge to hisab. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `kavach` 3.14.9 → **3.14.10** (`39bff501…`): TDX quotes of format v5 are verified, a payload started while another thread allocates no longer hangs, and what
  kavach keeps outlives a caller's allocation scope.
- `khanij` 1.1.0 → **2.1.0** (`6cf82404…`): the port from Rust to Cyrius, the repairs of its audit, and four bridges, to kimiya, pravash, dravya and
  badal, each a bundle of its own. The recipe takes the release's own source tarball instead of GitHub's tag archive, and the SHA256 matches the
  release's checksum file. It installs the released bundles and builds nothing, like `kimiya`: regenerating them would clone the libraries that the
  bridges stand on. So it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `kimiya` 2.0.2 → **2.1.0** (`0f663f67…`): the atomic weights of helium and beryllium are corrected. 2.1.0 has 35 atomic weights with all the digits the CIAAW
  gives, the Coulomb constant of CODATA 2022 and 35 newer formation rows, so results computed from them move.
- `libro` 2.11.3 → **2.15.0** (`f888ab9b…`): an RFC 3161 attestation names the hash that it attests, where a genuine response for one hash made an attestation for any
  other. 2.15.0 is an audit's repairs, some of which change what a caller sees. Chains written by 2.8.12 or later still verify.
- `mabda` 4.5.3 → **4.5.6** (`67a80b05…`): GPU kernels that compiled and computed wrong values are repaired.
- `majra` 2.13.0 → **2.13.1** (`31bedf76…`): ⚠ 2.9.0 to 2.13.0 free memory twice when they are built with cyrius 6.7.21 or newer, and nothing reports it. 2.13.1
  needs 6.7.21.
- `mela` 1.5.2 → **1.6.0** (`e816a922…`): packs, inspects and installs bundles over 16 MiB, up to a tar of 512 MiB. Text that is not UTF-8 is refused before it
  is saved.
- `mneme` 1.3.0 → **1.4.0** (`96e8a8bc…`): names, links, search and tags keep the letters of any script, HTML export escapes tags in a note, and `mneme serve`
  gives its memory back after each request.
- `muharrir` 0.23.5 → **0.24.0** (`7d4c35f2…`, computed from GitHub's tag archive): still Rust, and it needs Rust 1.100.
- `naad` 2.3.5 → **2.3.6** (`8a01f2df…`): the filter and the noise cost about half as much one sample at a time, and the compressor no longer reads memory that
  a caller took back.
- `nein` 1.9.3 → **1.9.4** (`c5a9a871…`): no answer changes; 63 of the 64 benchmarks are faster, by 44 % in the median.
- `nidhi` 2.3.0 → **2.3.1** (`8e26ec25…`): a refused allocation is reported to the caller, where it crashed or went on with half of what was asked for. A
  consumer needs cyrius 6.7.23, because hisab 3.6.0 does.
- `nous` 1.7.5 → **1.7.6** (`107523ff…`): an apt cache that cannot be opened is an error instead of "not found", an apt package's description is its text
  instead of the text's MD5 sum, and `mkdir_str` works on agnos. Its bundle needs cyrius 6.7.20.
- `patra` 1.17.0 → **1.17.7** (`15f53c16…`): built with cyrius 6.8.2. ⚠ Since 1.17.1 anything after the end of a statement is a syntax error; it used to be dropped, so
  `DELETE FROM t WEHRE id = 2` emptied the table. Crafted database files can no longer write outside a buffer or take 2 GB of memory.
- `pavan` 1.1.0 → **2.1.1** (`4b13a96d…`): the port from Rust to Cyrius, and two bridges, to pravash and impetus, each a bundle of its own. The recipe takes the release's own source tarball instead of GitHub's tag archive, and installs the released bundles
  without building, so it needs no network and no Rust, and leaves the roadmap's list of builds that need one.
- `prakash` 2.15.2 → **2.16.0** (`40a59d5e…`): three cells of the standard colour tables are corrected. 2.16.0 rounds the wavelength and temperature colours
  once, from the exact value.
- `pramana` 2.0.2 → **2.0.3** (`e7fbc848…`): JSON documents with a repeated key or a lone surrogate in a member nobody reads are read now; the median benchmark
  takes 0.70 of the time.
- `prani` 2.3.3 → **2.4.0** (`cb1cb5e3…`): a render keeps a third of the memory it did and a stream fill none, with the same samples in about half the time. The
  JSON decoders are stricter, and a consumer needs cyrius 6.7.23.
- `pravash` 2.0.1 → **2.1.0** (`11ca0a9c…`): the default shallow-water step keeps the water's volume, a steep bed no longer counts as a breaking wave, and
  decoding JSON is safe inside a caller's allocation scope. A consumer needs cyrius 6.7.23.
- `raasta` 1.0.0 → **1.1.0** (`c306b73e…`, computed from GitHub's tag archive): its last Rust release. It needs Rust 1.100, and its
  `cargo build` waits for a network. 2.0.0 is the port to Cyrius.
- `ranga` 2.4.0 → **2.5.0** (`8897f2c0…`): GPU compute for NVIDIA cards, not yet run on one, and `gpu_resize` takes bilinear and bicubic.
- `salai` 0.1.0 → **0.5.0** (`64c9f4e5…`, computed from GitHub's tag archive): the first pinned source; it had none. Upstream makes tags and no release. Still Rust,
  and it needs Rust 1.100, like `muharrir`.
- `samay` 1.5.1 → **1.5.2** (`02d7fab5…`): a snapshot with a name in Latin-1 is read again, where the whole scheduler was lost.
- `sangha` 2.0.2 → **2.0.3** (`092604ba…`): a JSON document that repeats an unknown key reads, as in Rust, and none is refused for its length alone. Every value
  is 2.0.2's. The bundle needs the stdlib of cyrius 6.7.24.
- `shabdakosh` 3.2.0 → **3.3.0** (`6be50df6…`): validation of the built-in English dictionary flags no word (3,113 before), script detection finds Vietnamese,
  IPA and halfwidth kana, and a lookup allocates nothing. The recipe installs the CMU dictionary's notice beside the data.
- `shakti` 0.7.4 → **0.7.5** (`63e98551…`): ⚠ security: a caller with a file size limit of 0 could run a command that the audit log did not show, and as uid 0
  the fallback to `su` could accept a password that nobody had checked.
- `shravan` 2.12.6 → **2.12.7** (`850acad6…`): the codecs' tables survive a caller that hands its heap back; the next call crashed or answered with wrong
  samples.
- `sigil` 3.14.4 → **3.16.1** (`0049056d…`). ⚠ Breaking in 3.14.11, 3.15.0, 3.15.1 and 3.16.0: RSA keys under 2,048 bits, a time of 0, an extension given twice and more are
  refused, and unused functions are gone. The recipe installs the released bundles and builds nothing, because 3.16.1 pins cyrius 6.8.1, which has no package here.
- `svara` 3.14.0 → **3.15.0** (`a19b18e1…`): a synthesis context can be reset and used again, a sequence can be streamed at any speed to a sink that can stop
  it, and svara no longer writes over memory its caller took back. A consumer needs cyrius 6.7.23 and moves hisab, naad and goonj in the same step.
- `t-ron` 2.2.5 → **2.2.6** (`fd015363…`): a host that takes a call's memory back no longer gets wrong verdicts from the next one. ⚠ `tron_policy` accepts
  policies sent as JSON now: deny it by name for an agent allowed `*` or `tron_*`.
- `takumi` 1.1.6 → **1.1.7** (`e96250c2…`): ⚠ 1.1.6 wrote `[[x]]` for a line that starts with `[x]` in a build step, so systemd units, desktop files and configs
  in packages were broken. **Packages from 56 recipes here and 5 in bazaar need a rebuild with 1.1.7.** The release has no checksum file.
- `tanmatra` 2.1.0 → **2.2.0** (`cdb5ef7c…`): every bridge of the Rust crate is ported, and five accessors no longer read outside their tables.
- `tara` 1.0.0 → **2.2.0** (`8eec56de…`): the port from Rust to Cyrius, with three bridges, to prakash, ushma and kimiya, each a bundle of its own. 2.1.2
  repairs the same heap overflow as falak 2.1.1. The recipe takes the release's own source tarball instead of GitHub's tag archive, and the SHA256 matches the
  release's checksum file. It installs the released bundles and builds nothing, for falak's reason: tara pins 6.7.24. So it needs no network, and leaves the
  roadmap's list of builds that need one. The mean molecular weight follows kimiya 2.1.0's atomic weights (at most 21.2 parts per million), and the optics
  bridge stays right after an arena is reset. A program with a bridge moves prakash, ushma and kimiya with it.
- `ushma` 2.0.1 → **2.1.0** (`08868f6d…`): ⚠ built with cyrius 6.7.24, 2.0.1 crashes when a refusal at DEBUG reports a number longer than 64 characters. 2.1.0
  also refuses `-0` as a count.
- `vanaspati` 1.0.0 → **2.2.0** (`ce718907…`): the port from Rust to Cyrius, the repairs of its audit, three bridges, to badal, ushma and
  pravash, each a bundle of its own, and five functions that answer differently since 2.2.0, dry mass in `allocate` among them; its migration
  guide says what a caller does. The recipe takes the release's own source tarball instead of GitHub's tag archive, and the SHA256
  matches the release's checksum file. It installs the released bundles and builds nothing, for falak's reason: vanaspati pins 6.7.24. So
  it needs no network and no Rust, and leaves the roadmap's list of builds that need one. The tag `taxonomy` goes, since the library has
  none; `growth` and `ecosystem` are new.
- `varna` 2.6.0 → **2.7.0** (`5fde17ff…`): which code point belongs to which script comes from Unicode 18's own data, English has 16 vowels instead of 12, and
  Japanese and Korean are also found by a query for Han.
- `vidya` 3.0.0 → **3.0.1** (`4066eaba…`): 3.0.0 lacked its whole `build` group, three topics with 33 examples. The server answers 400 to a request without a
  `Host` header.
- `yukti` 2.5.0 → **2.5.3** (`bad5cf89…`): built with cyrius 6.8.0, the same bytes as the released program.

### Changed — base versions

- `bannermanor` 1.10.0 → **1.11.0** (`6c6db700…`): on AGNOS a banner in a terminal emulator's window is colored, cut and aligned to that window, and bnrmr runs
  where /proc is not mounted.
- `bazaar` 1.0.7 → **1.0.9** (`6e94215e…`): the release beside zugot 1.0.9.
- `chakshu` 0.12.1 → **0.12.2** (`3cc94b37…`): on aarch64 the process table appears, and in shu-ai the overlay can be left while the gateway is silent.
  `--explain` gives up after ten minutes without a byte.
- `commandress` 1.6.0 → **1.8.0** (`1b57ec13…`): a config can be under `~/.config`, and the prompt no longer paints characters that reorder or hide text.
- `cyim` 1.13.2 → **1.14.0** (`5d925a4c…`): a signal from outside gives the terminal back, a save keeps a file's extended attributes, and `--regex=bre` is
  GNU's. A regex search that gives up exits 2 and writes nothing.
- `hapi` 1.7.1 → **1.7.2** (`0a1bef73…`): `adopt` and `fmt` work on AGNOS, and a change that was made but reported as failed is no longer undone, which could
  lose the last copy of a file.
- `iam` 1.2.1 → **1.3.0** (`edf2b7bb…`): a second AMD GPU that sleeps is no longer switched on by every run. The program is 169,568 bytes, from 611,456.
- `kii` 2.7.0 → **2.8.0** (`19990177…`): progressive JPEGs render, reduced colour in a JPEG matches libjpeg-turbo's (so most colour JPEGs draw other pixels),
  and reading a file takes half the memory.
- `kriya` 1.9.3 → **1.9.5** (`e245f02c…`, computed from GitHub's tag archive): `rm`, `find -delete` and `mv` know a protected directory by any path to it, `date` has
  its output formats, and an option value that is a word is matched whole. Built here with cyrius 6.7.24, it is the same bytes as the released program.
- `owl` 1.6.1 → **1.6.2** (`b5532008…`): `--diff` says why it cannot compare a file, where it printed nothing or marked every line, and a small repository no
  longer costs 4.3 GB to view.
- `rust` 1.96.0 → **1.100.1** (`0478d9d8…`, matches upstream's checksum file, and the archive's signature is good): `salai`, `muharrir` and `raasta` need Rust 1.100.
  The build options are rewritten: the old ones could not have built 1.96 either, because `changelog-seen` left Rust in 2024 and 1.100.1 refuses an option it
  does not know. `pkgconf` and `llvm` join the build dependencies and `zstd` the runtime ones, because the compiler links it. The license is `MIT OR Apache-2.0`, and the installer's
  own records, which name the build directory, no longer go into the package.
- `sit` 1.13.4 → **1.13.5** (`9c1fbbb8…`): faster reads and writes, and signing that does not branch on secrets.
- `agnos-kernel` and `cyrius`: as in marketplace, above.

### Changed — third-party recipes

- `helix` (desktops, still 25.07.1) builds from upstream's own source archive (`2d0cf264…`), which holds all 245 tree-sitter grammars. From GitHub's tag archive a build
  downloads each one, and one of their repos is gone, so it could not finish. The program now also knows that its runtime files are in `/usr/lib/helix/runtime`: without
  that it started without themes, queries and grammars. The grammars' sources no longer go into the package, and `gcc` joins the runtime dependencies for the C++ library.

### Checked

Every recipe above, and every other one that lists a cyrius toolchain, was built with takumi 1.1.6, with no network and with only the toolchains that it lists: 56
packages, each installed into a scratch root with ark 1.5.4, file for file what was built. Not built: `ai/ifran`, `base/bazaar`, `muharrir`, `raasta` and `salai`, which need
a network. `kiran` stays at 1.0.0: 1.1.0 is a tag whose release did not finish.

takumi cannot build `rust` (size, and a download) or `helix` (crates from the network), so their recipes' steps ran outside it, `rust` against a prebuilt LLVM 22.1.8, the version that `llvm` here has. The installed
Rust built, tested and linted a small program. With it `helix` and its 245 grammars built, and the installed `hx` finds them. `cbindgen`, `greetd`, `tuigreet`, `yazi`, `muharrir`, `raasta` and `salai` pass
`cargo check` with upstream's build of Rust 1.100.1.

## [1.0.9] - 2026-12-10 — pinned first-party sources

Six recipes follow releases made since 1.0.8, and every first-party recipe now names its exact release file, so
the next upstream release cannot break it. The first-party recipes were also built end to end, which 1.0.8 had
not done, and that found faults in takumi and ark, which the takumi 1.1.6 and ark 1.5.4 here fix. The same was done for
part of `base/`, where 18 recipes that could not build now do.

### Changed — first-party sources name their release file

- **103 recipes move from `github_release` + `release_asset` to a pinned `url`.** takumi resolves the old form
  through GitHub's "latest release", so `ark` and `takumi` failed their hash check as soon as upstream released
  again. Reasons and consequences: [ADR 0006](docs/adr/0006-pinned-first-party-sources.md). Versions, hashes
  and build steps are unchanged by this move.
- This also repairs the 15 recipes with `release_asset = "source"`, which named no file and could not be
  fetched: `aethersafta`, `badal`, `brahmanda`, `dravya`, `falak`, `hisab-mimamsa`, `jyotish`, `kana`,
  `khanij`, `muharrir`, `pavan`, `raasta`, `sutra-community`, `tara`, `vanaspati`. They use GitHub's tag archive.
- `abacus`, `salai`, `seema` and `tanur` keep the old form. They have no release yet.

### Changed — marketplace versions

Every SHA256 was computed from the downloaded file. Those of `phylax`, `nous` and `sigil` also match the
release's own checksum file; `ark`, `takumi` and `agnova` publish none, and `agnova` uses GitHub's tag archive.

- `agnova` 0.7.2 → **0.7.3** (`639fd419…`): no longer lists `agnosys`, which zugot dropped in 1.0.8. Built here
  from source, it gives the same bytes as the released binary.
- `ark` 1.5.1 → **1.5.4** (`423c2539…`): gives installed files the mode their package records, where every file
  used to be 0644. It refuses a setuid file without a trusted signature or `--allow-setuid`. It installs packages
  of up to 2000 MiB of files, where 1.5.3 and earlier stop at 16.
- `nous` 1.7.4 → **1.7.5** (`41a7e8be…`).
- `phylax` 1.3.3 → **1.4.0** (`14f60277…`): detects the EICAR test file, has 18 built-in rules, and no longer
  reports every ordinary program, so `scan` exits 0 for one. `scan` and `report` exit 2 if they could not check
  everything, and a rules file with an error in it stops the command.
- `sigil` 3.14.0 → **3.14.4** (`86b425e9…`): an audit's security fixes, with breaking changes in 3.14.1 and 3.14.2;
  read its CHANGELOG before building against it. Authenticode signatures made by 3.14.0 and earlier must be redone.
- `takumi` 1.1.3 → **1.1.6** (`f1925a39…`): accepts a source that is one plain file, records file modes, and unpacks
  sources of up to 2000 MiB, where it stopped at 16. `pie` no longer breaks shared libraries, and a build can hard-link
  between its own directories.
  ⚠ Its packages are `.ark` format 2, which ark 1.5.2 and earlier cannot read. Move both together.

### Fixed

- `ark`: the recipe created `/var/lib/ark`, `/var/cache/ark` and `/etc/ark`, and allowed the sandbox to write
  there. ark uses none of them. It is now `/var/lib/agnos/ark`, `/var/cache/agnos/ark` and `/etc/agnos/ark`.
- `phylax`: the sandbox named `~/.phylax/`, which phylax does not use. It now allows reading
  `~/.config/phylax/`, where the configuration is, and writing `/tmp`, where the daemon puts its socket. The
  header no longer claims fanotify scanning; phylax watches with inotify.
- Four `base/` recipes that could not build, each built now in takumi's sandbox:
  - `libaio` 0.3.113 (`2c44d1c5…`) and `xmlto` 0.0.29 (`40504db6…`): pagure.io closed in 2026 and their URLs answer
    404. Both projects are on Codeberg now. libaio uses the release file there. xmlto has none, so it uses the
    copy Fedora keeps, which has the same files as upstream's tag; it needs autoconf, automake and flex to
    build, and its runtime packages, because it makes its own man pages.
  - `gn` 20260417-ab5eb178 → **20260509-78e67afc** (`d12db3fd…`): googlesource dates an archive with the time of the
    request, so its hash is never the same twice. Fedora keeps this commit's, with the same 915 files as upstream.
    The old steps could not have worked: `gen.py` asks git for its version, and an archive has no git tree. gcc
    builds it, so clang is no longer a dependency. Its own tests pass.
  - `coreutils` 9.11: `libstdbuf.so` did not link, because takumi's `pie` flag adds `-pie` to every link. The flag is
    gone, and the programs are still PIE, because gcc is built that way. `/usr/sbin/chroot` was a link to nothing.
- Fourteen more `base/` recipes that could not build, at the same versions:
  - `glibc` and `bzip2` named patch files that were not here. They are Linux From Scratch's, and are beside the recipes
    now (`glibc-fhs-1.patch`, the one LFS uses for 2.43, and `bzip2-1.0.8-install_docs-1.patch`). glibc's tests run in
    parallel, because one at a time they can pass takumi's hour. ⚠ `/lib64/ld-linux-x86-64.so.2` pointed to `/lib`, which
    agnova makes a real directory, so no dynamic program would have started; it points to `/usr/lib` now. bzip2's
    links in `/usr/bin` pointed into the build directory, and its makefiles ignored the hardening flags.
  - `gmp`: `configure` found no working compiler, because a test in it is not valid C23, gcc's default since 15. ⚠ It
    also built for the CPU of the build host, and such a package does not run on an older one. With `--enable-fat` it
    chooses its routines when it starts.
  - `meson` and `gyp` were installed with pip, which needs `setuptools`, and no recipe has it. Both now run from a
    directory of their own. 86 recipes need meson.
  - `dbus` and `linux-pam` ran `./configure`, which upstream removed. They are built with meson, here and in `desktops/`.
    dbus no longer lists `libcap-ng`, which it does not use.
  - `util-linux`: `make install` wanted to be root. `wall` is therefore no longer setgid `tty`, so only root can use it to
    write to other users' terminals. `lastlog2` and udev support are off: they need packages the recipe does not
    list, and `eudev` needs `util-linux`.
  - `json-c`: CMake 4 refused its `apps/`. `libcap`: if Go was installed it also built its Go part, which failed. `kmod`
    did not list `scdoc`. `libpsl` was given an option value that does not exist. `p11-kit` made a directory that its
    source already has. `nss` did not list `ninja`, copied its files from the wrong directory, and needs gyp
    without its parallel workers.
- `p11-kit` and `nss` both installed `/usr/lib/libnssckbi.so`, so ark refused the second. It is nss's again. p11-kit's
  link would have left NSS programs with no trusted certificate authority, because nothing fills the directory it reads.
- `edge/`: `glibc` had no `/lib64` loader at all, and ended with an `ldconfig` that a build cannot run. `dbus` was a debug
  build, for a session socket directory inside the build's, and did not list `expat`. `util-linux` had base's fault, and its `lsfd` does not compile with glibc 2.43, so it is left out. `libcap` as in base.
- `icu`, `libdvdread` and `rsync`: their files had moved, and the old addresses answer 404. `rsync` is the same file. `icu` and
  `libdvdread` are the files their projects publish now, with the published checksums. libdvdread 7 has no `./configure`, so it
  is built with meson.
- Seven `browser/` recipes no longer name patches that were never written. Their own configuration already does what the
  names describe. They do not build yet; see Known.
- `build-order.txt` had `json-c` and `p11-kit` before the `cmake`, `ninja` and `meson` that build them, and would have had
  `kmod`, `linux-pam` and `dbus` too. Still 234 packages.
- `docbook-xsl` 1.79.2: `VERSION.xsl`, which every main stylesheet imports, was not installed, and `|| true` hid it.
  It now also ships `/etc/xml/catalog`, which maps the stylesheets' web addresses to the local files. Without it
  xmlto, which does not use the network, could not find them.
- `scripts/validate_recipes.py --check-against ../bazaar` checks bazaar. It never had: it skips any path with a part
  that starts with a dot, and `..` is one, so it read no file and answered "OK". It now looks at paths below the
  tree it was given, at `recipes/` when there is one, says how many recipes it read, and fails on none.
  bazaar's 90 recipes pass.

### Added

- `scripts/validate_recipes.py` rejects `github_release` on a recipe that has a `sha256`, and a `MacCracken/*`
  URL whose version is not the recipe's. On the 1.0.8 tree it reports all 103.
- It also rejects a recipe whose patch file is not beside it.

### Verification

- **First-party recipes: 129.** Matching their newest release: 117 before, **123 now**. The other six have no
  release file to match: `abacus`, `salai`, `seema`, `tanur`, `edge/agnos-edge-agent` and `edge/esp32-agent`.
- **Sources pinned to a version: 20 before, 123 now.** All 123 were downloaded through the recipe's own URL, and
  the hashes match.
- **Built with the published takumi 1.1.5, in its sandbox: 79 of the 123. Installed with ark 1.5.3 into scratch
  roots: 74 of those 79.** The 29 recipes takumi 1.1.3 could not unpack all build; 24 of them install, each
  the same bytes as the release. `shakti` was installed with `--allow-setuid`. The recipes that compile with
  cyrius were built with `base/cyrius`'s files laid over `/usr` by hand, because takumi cannot unpack it.
- **takumi 1.1.6 and ark 1.5.4 add 26 recipes to that, and the five `secureyeoman` packages: 105 of the 123 build and
  install.** The 79 were not all built a second time.
- **The 14 repaired `base/` recipes, with the copies of them in `edge/` and `desktops/`: all 19 build with takumi 1.1.6
  and install with ark 1.5.4.** The 14 install into one root, and programs start there. Only `bzip2`, `gyp` and `kmod`
  build with takumi 1.1.5.
  - Every program is position-independent, and no package needs a library that its recipe does not account for.
  - Their own tests pass: `gmp` 199, `linux-pam` 77, `json-c` 25, `dbus` 6, and `libcap`'s.
  - `glibc`: 7,105 of 7,398 tests pass in the sandbox and 163 fail. 157 of those pass outside it: most want to write to
    `/tmp`. The other 6 come from the host, which has newer kernel headers than glibc 2.43 knows.
- `validate_recipes.py`: clean before and after. `takumi validate`: 5 invalid recipes before and after, the
  five with no file to hash.
- `dist/zugot.cyr` regenerated: 543 names, unchanged. `cyrius lint` is clean.

### Known

- ⚠ **Build with takumi 1.1.6 or later, and install with ark 1.5.4 or later.** takumi 1.1.5 cannot unpack 27 of the
  first-party sources and 59 of `base/`'s, and fails on most packages that link a shared library, `openssl` and
  `python` among them.
- Eight recipes have a source over 2000 MiB, takumi's limit: `rust`, `llvm`, `firefox`, `librewolf`, `chromium`,
  `qt6-webengine`, `noto-fonts` and `nvidia-cuda-toolkit`. The roadmap has the plan for them, "Packages over 2 GB".
- ⚠ On agnos itself, no package with a file over 4,243,456 bytes can be installed yet. That is a limit of its kernel, filed
  there.
- `zen`, `brave` and `midori` need a network to build. `falkon` has not been tried with Qt WebEngine.
- Twelve `ai/` recipes use pip, which needs a network or `setuptools`, and cannot build in takumi's sandbox.
- No recipe makes the `messagebus` user, so `dbus-daemon --system` does not start yet.
- 16 recipes need a network to build, which takumi does not allow: `base/bazaar` and 15 Rust ones.
- `jyotish` holds a symlink that takumi refuses, and `sutra-community` packages only its README.

Lists and causes are in `docs/development/roadmap.md`.

## [1.0.8] - 2026-12-10 — first-party release sync, ISO tool recipes

### Security

- `shakti` 0.7.0 → **0.7.4** (`9fe1f8e3…`): fixes a root hole. In every earlier version any user could
  choose the policy file with `-p`, and so run commands as root. The old recipe also installed the program
  mode 0755, so it could not escalate at all; it is now 4755, as upstream's installer sets it. The source is
  a pinned URL, because GitHub's "latest release" for shakti is still 0.2.2. No policy is shipped.

### Added

Eight recipes in `base/` for the AGNOS image's command-line tools, at their latest releases. Each SHA256 was
computed from the download and matches upstream's checksum file, except `kriya`: it uses GitHub's tag
archive, because its release has no checksum file and no source tarball. Their install steps have been
checked against the release contents, not run.

- `kriya` **1.9.3** (`e1153a2b…`): coreutils-equivalent, 38 utilities in one program. Their names belong to
  coreutils, findutils, grep and which, so the links are in `/usr/lib/kriya/bin` and not in `/usr/bin`.
  Built from source, with no network, to the same bytes as the released binary.
- `commandress` **1.6.0** (`420e25e5…`): shell prompt, installed as `cmdrs`.
- `sit` **1.13.4** (`24f19674…`): version control.
- `hapi` **1.7.1** (`f7d2d064…`): dotfile manager.
- `iam` **1.2.1** (`f405c91c…`): system information.
- `chakshu` **0.12.1** (`6b82edf6…`): system monitor, installed as `shu`. Upstream marks it a pre-release,
  so it uses a pinned URL.
- `bannermanor` **1.10.0** (`ad1535e8…`): ASCII banners, installed as `bnrmr`, with its fonts and man page.
- `kii` **2.7.0** (`eb339ca9…`): image to terminal art.

All eight are Linux builds, and each recipe says so. `kriya` and `kii` also release an AGNOS build.

- `build-order.txt` gains a tier for them, with `base/cyrius`, which compiles kriya: 225 → 234.
- Base count 165 → 173, total 563 → 571.
- `dist/zugot.cyr` regenerated with `scripts/gen-dist.sh`: 536 → 543 names. It gains these eight and `agnodrm`,
  and drops `agnosys` and `murti`. bazaar's vendored `lib/zugot.cyr` follows on the next zugot tag.

### First-party release sync — 2026-12-10

Every recipe whose source is a `MacCracken/*` repo, checked against that repo's latest published release:
120 recipes, 100 changed (89 to a new version, 11 repaired at the version they had), 15 already current, and
5 that cannot move (below). **Every SHA256 was computed from the downloaded file.** Release assets also
match GitHub's asset digest, and the release's own checksum file where there is one (`agnova`, `ark`,
`bhava`, `bullshift`, `kiran`, `mela` and `takumi` have none). `bhava`, `kiran`, `agnova`, `gnoboot` and
`mela` use GitHub's tag archive, which no upstream checksum covers.

⚠ The new install steps have been checked against the contents of each release, not run end to end.

#### base

- `cyrius` 6.2.12 → **6.7.18** (`1411e773…`), here and in marketplace. **The old layout did not work**:
  `cyrius` looks for its compiler and stdlib under `$CYRIUS_HOME/versions/<version>`, and the recipe put
  them in `/usr/bin` and `/usr/lib/cyrius/lib`, so a packaged `cyrius` could build nothing. It now installs
  that tree at `/usr/lib/cyrius`, with a small `/usr/bin/cyrius` that points at it. Checked by rebuilding
  hisab 3.5.0 with it, offline: the same bytes as the released binary. The `cc5` and `cyrc` symlinks are
  gone, and so is `/usr/bin/ark`, a stub that collided with the `ark` package.
- `agnos-kernel` 1.45.10 → **1.57.19** (`29c4daef…`), here and in marketplace. Both install the released
  image. The source tarball now needs sibling checkouts of kashi and rekha to build.
- `kybernet` 1.3.4 → **1.12.0** (`b88625bf…`), here and in marketplace. Both install the released binary,
  because compiling it clones four git deps. As before, base installs it as
  `/usr/bin/kybernet` and marketplace as `/sbin/init`.
- `cyim` 1.7.3 → **1.13.2** (`a0c6ae79…`): its grammars are built in, so the copy in `/usr/share/cyim`,
  which it never read, is no longer installed.
- `owl` 1.4.0 → **1.6.1** (`0528cfc8…`): the tarball has no `grammars/` any more (49 are built in), so the
  old install step would have failed.
- `bazaar` 1.0.2 → **1.0.7** (`9d14778c…`).

#### marketplace — Rust recipes rewritten for the Cyrius releases

Language, groups, tags, dependencies, build steps and header comments all changed.

- Libraries, which now install `dist/` (the bundles and their `.deps`), `src/`, `cyrius.cyml` and `VERSION`
  under `/usr/lib/<name>`: `bijli` 1.1.0 → **2.0.1** (`55ce0b53…`), `bodh` 1.0.0 → **2.0.2** (`35373e3a…`),
  `dhvani` 1.1.0 → **2.11.3** (`98dc5549…`), `garjan` 1.1.0 → **2.8.0** (`5fde8a36…`), `ghurni` 1.0.0 →
  **2.8.0** (`c97da523…`), `goonj` 1.4.3 → **2.3.2** (`a29adf93…`), `impetus` 1.3.0 → **2.0.0**
  (`6c7df766…`), `jantu` 1.1.0 → **2.0.2** (`e685cb3a…`), `jivanu` 1.0.0 → **2.0.3** (`b5ae00ad…`), `kimiya`
  1.1.1 → **2.0.2** (`c42c5553…`), `mastishk` 1.1.0 → **2.0.2** (`50233a66…`), `mela` 0.1.0 → **1.5.2**
  (`08d91321…`), `naad` 1.2.5 → **2.3.5** (`47e10735…`), `nidhi` 1.1.0 → **2.3.0** (`b500d20f…`), `prakash`
  1.2.0 → **2.15.2** (`e5894e05…`), `prani` 1.1.0 → **2.3.3** (`3d7f7c3e…`), `pravash` 1.2.0 → **2.0.1**
  (`316ff19d…`), `ranga` 1.0.0 → **2.4.0** (`9b336adf…`), `samay` 0.1.0 → **1.5.1** (`841df0c7…`), `sangha`
  1.0.0 → **2.0.2** (`1ebea2f2…`), `sankhya` 2.0.0 → **3.4.0** (`9b020119…`), `shabda` 2.0.0 → **3.2.0**
  (`df763afa…`), `shabdakosh` 2.0.0 → **3.2.0** (`bcd4bbf9…`), `sharira` 1.1.0 → **2.1.2** (`c9c2d827…`),
  `soorat` 1.0.0 → **2.0.1** (`e6127a86…`), `svara` 2.0.0 → **3.14.0** (`1a1f374d…`), `szal` 2.0.0 →
  **2.3.3** (`98f09493…`), `tanmatra` 1.2.1 → **2.1.0** (`d5d3f768…`), `ushma` 1.3.0 → **2.0.1**
  (`6dc3b69a…`).
- `selah` 2026.3.17 → **1.0.2** (`3bf5cc11…`): the number goes **down**, because upstream left date
  versions. selah is now a library; its GUI and CLI moved to taswir, which has no release yet.
- `jalwa` 2026.3.22 → **1.5.2** (`6de7f26c…`): the number goes **down** with the port. Audio only for now.
- `mneme` 2026.3.18 → **1.3.0** (`3daf01a0…`): the number goes **down** with the port. License corrected to
  `AGPL-3.0-only`. Built from source, byte-identical to the released binary.
- `aethersafha` 0.1.0 → **0.18.2** (`55be8a36…`): no longer a Wayland compositor, so the Wayland, libinput
  and Mesa dependencies are gone. License corrected to `AGPL-3.0-only`.
- `agnosai` 1.1.0 → **2.6.1** (`5e3d92a2…`): the program is `agnosai` now, not `agnosai-server`. ⚠ It
  listens on every interface with authentication off until it is configured. The recipe says how.
- `stiva` 2.0.0 → **3.2.0** (`33832a64…`): now a program, not a crate. License is `GPL-3.0-or-later`, which
  upstream's LICENSE, manifest and README all say.

#### marketplace — program recipes that were really libraries

These installed a self-test or a "ready" message as `/usr/bin/<name>`, and not the library. They now install
the library, as above, and no program: `abaco` 2.3.0 → **2.8.0** (`d6d809e9…`), `avatara` 2.7.2 → **2.17.0**
(`d8d23240…`), `hisab` 2.6.6 → **3.5.0** (`733bc50e…`), `itihas` 2.3.5 → **2.7.0** (`f125d268…`), `kavach`
3.4.2 → **3.14.9** (`bc4d9586…`), `libro` 2.7.4 → **2.11.3** (`b0b38c99…`), `majra` 2.4.7 → **2.13.0**
(`79b6e1e6…`), `nein` 1.5.3 → **1.9.3** (`a91fe6ed…`), `nous` 1.2.6 → **1.7.4** (`d0f497f0…`), `shravan`
2.3.2 → **2.12.6** (`691e1c28…`), `sigil` 3.7.16 → **3.14.0** (`eeb758d4…`), `t-ron` 2.1.6 → **2.2.5**
(`3cb123d2…`).

#### marketplace — renamed

- **`agnosys` 1.4.3 → `agnodrm` 1.8.1** (`949bbbc8…`), following upstream, which renamed the project and cut it
  down to the udev and DRM device model. Its trust, security, syscall and logging modules now live in sigil,
  kavach, aegis, cyrius and sakshi. The old recipe could no longer find its release file. No recipe depended
  on `agnosys`. ⚠ agnova 0.7.2 still lists `agnosys` in its default packages, and needs a release that drops it.

#### marketplace — other Cyrius recipes

- Built from source now, with no network, byte-identical to the released binaries: `agnoshi` 1.7.0 →
  **2.2.0** (`40b5e253…`), `agnova` 0.1.0 → **0.7.2** (`49687334…`), `gnoboot` 0.6.0 → **0.9.0**
  (`749f8f76…`), `yukti` 2.2.5 → **2.5.0** (`83aab2df…`).
- Prebuilt binary now, because compiling them clones git deps: `argonaut` 1.8.3 → **1.20.0** (`843b1737…`),
  `daimon` 1.2.9 → **2.5.6** (`b8ff7087…`) (its unit passes the port as a bare argument; there is no
  `--port`).
- `ark` 0.8.0 → **1.5.1** (`c4fb3bae…`): its install step held a literal `\n`, which put the binary at a
  wrong path.
- `aegis` 1.0.1 → **1.2.2** (`3449c667…`): the service unit is gone. The program prints one line and exits,
  so `Restart=always` would have restarted it every five seconds.
- `vidya` 2.7.3 → **3.0.0** (`eb51d376…`): installs the prebuilt tarball, with a wrapper that starts it in
  `/usr/share/vidya`, the only place it finds its content.
- `takumi` 0.1.0 → **1.1.3** (`78088a84…`): first real release in the recipe.
- Version and hash, with small changes to dependencies and steps (static binaries no longer list `glibc`,
  and the libraries install as above): `agnostic` 0.4.0 → **0.4.5** (`8ee1a817…`), `agnostik` 1.3.1 →
  **2.0.0** (`3ae710a6…`), `ai-hwaccel` 2.3.12 → **2.5.6** (`09436db2…`), `bote` 2.7.6 → **3.8.15**
  (`1bdc83c6…`), `hoosh` 2.4.6 → **2.12.3** (`4d869754…`), `ifran` 2.5.0 → **2.5.1** (`254ede20…`), `mabda`
  3.2.2 → **4.5.3** (`f9a3ac22…`), `patra` 1.11.2 → **1.17.0** (`42233334…`), `phylax` 1.2.0 → **1.3.3**
  (`37c95993…`), `pramana` 2.0.0 → **2.0.2** (`76817f90…`), `varna` 2.4.3 → **2.6.0** (`183cda86…`).

#### marketplace — still Rust or prebuilt

- `bhava` 2.0.0 → **2.1.0** (`e2533b0d…`).
- SecureYeoman: `secureyeoman` 0.5.3 → **0.5.5** (`76ac2a4c…`), `secureyeoman-agent` 0.5.3 → **0.5.5**
  (`8bd210a1…`), `secureyeoman-lite` 0.5.3 → **0.5.5** (`8bd210a1…`), `secureyeoman-primary` 0.5.3 →
  **0.5.5** (`76ac2a4c…`), `secureyeoman-sqlite` 0.5.3 → **0.5.5** (`cd61bc05…`). They start with `start`,
  the documented command, not `--serve`.
- `tarang` 2026.3.18 → **1.0.0** (`9b2dd60c…`): the number goes **down**, because upstream left date
  versions.
- `shruti` 2026.3.21 → **2026.3.20** (`03964fdd…`): 2026.3.21 is a tag with no release, so the recipe moves
  back to the published one. The `--engine-only` service is gone; the program has no such option.
- Same version, repaired. Their source is a prebuilt tarball, but the steps ran `cargo build`. They now
  install what the tarball holds, and all but `photisnadi` gain the `sha256` they lacked: `aequi`
  (`98ad55b0…`), `bullshift` (`bb990276…`), `delta` (`655d6ab6…`), `nazar` (`3e90a786…`), `photisnadi`
  (`be446b6b…`), `rahd` (`261becfd…`), `rasa` (`77eaddac…`), `sutra` (`4df3b55f…`), `tazama` (`d09be2d2…`),
  `vidhana` (`7c7b2834…`). `bullshift` and `rasa` release only a server, not the application.
- `kiran` 1.0.0 (`643a4861…`): no release file, so it uses the tag archive, and its `sha256` is filled.
- Licenses corrected against upstream: `rasa` and `tazama` `AGPL-3.0-only`, `bullshift` and `photisnadi`
  `MIT`, `aequi` `MIT OR AGPL-3.0-only`.

#### ai, edge

- `ai/ifran` 2.5.0 → **2.5.1** (`2b25aced…`), from upstream's own draft of this recipe.
- `secureyeoman-edge` 0.5.3 → **0.5.5** (`34d7a553…`): it needs `glibc`; the recipe said it was static.

#### Not updated

- `abacus`, `salai`, `seema`, `tanur`: no release yet.
- `edge/agnos-edge-agent`: its asset answers 404, and no later agnosticos release has one.
- ⚠ takumi 1.1.3 cannot unpack a release asset that is a bare binary. 26 of these recipes use one, and 3 of
  the new ones (`commandress`, `sit`, `kii`). See `docs/development/roadmap.md`, which lists this and the
  other open items.
- Validators: `validate_recipes.py` is clean, as before. `takumi validate` goes from 25 invalid recipes to
  5, the five above that have no file to hash.

### Removed

- **`marketplace/murti.cyml`**: the recipe built a repo that no longer exists. `MacCracken/murti` was a pre-pivot Rust crate (0.1.0, a broker over 15 external inference engines; the recipe's `sha256` was never populated). It was deleted from GitHub on 2026-11-10. AGNOS's plan has no murti package: the model-load seam it was meant to provide lives inside hoosh (agnosticos `docs/development/planning/murti.md`). This reverses the earlier call to keep it as a roadmapped placeholder, since there is no longer anything to wait for. No other recipe depended on it.
  - Marketplace count 112 → 111, total 563.
  - `docs/development/roadmap.md` no longer lists it among the recipes awaiting a first tag.
  - `dist/zugot.cyr` dropped it when the index was regenerated on 2026-12-10.

### Changed

- **`marketplace/agnostic.cyml`** 0.3.0 → **0.4.0**, the latest release. Nothing in the recipe's shape moved:
  still the static native binary, and a crew's new `target` needs no change here, because
  `AGNOSTIC_TARGET_HOSTS` is the operator's to set. **SHA256 verified** (`84bf92b5…`): computed from the
  downloaded release asset, and it matches the GitHub API asset digest and the release's `SHA256SUMS`.
- **`marketplace/agnostic.cyml`** 2026.3.18 → **0.3.0**: rewritten for the native
  binary agnostic has been since its Cyrius port. The recipe still described the
  Python container (`pip install`, `docker build`, `python run_tests.py`, a
  Postgres data directory, port 8000 as Chainlit). Now: `runtime = "native-binary"`,
  a `cyrius` group, no runtime dependencies (the binary is static, checked with
  `file` and `ldd`), `release_asset = "agnostic"`, and a sandbox of
  `/var/lib/agnostic/`. ⚠ The version line restarts with the port, so 0.3.0 reads
  as lower than 2026.3.18. **SHA256 verified** (`57a6d15f…`): computed from the
  downloaded release asset, and it matches the GitHub API asset digest and the
  release's `SHA256SUMS`.
- **`marketplace/varna.cyml`** 1.0.0 → **2.4.3**: rewritten for the Cyrius
  library varna has been since its 2.0 port (Cyrius toolchain pinned to 6.6.20).
  The recipe still described the Rust 1.0.0 crate (`groups`/tags carried
  `rust`, `build = ["rust"]`, `cargo build`/`cargo test`, and the install
  copied `Cargo.toml`).
  Now: `build = ["cyrius"]`, `cyrius`
  group and tag, `release_asset = "varna-*-src.tar.gz"` (the `git archive`
  tarball the varna release workflow publishes),
  `make = "cyrius deps && cyrius distlib --all"`,
  `check = "cyrius deps --verify && cyrius tests"`. The install ships
  `dist/varna.cyr` + `dist/varna-core.cyr`, their `.deps` sidecars,
  `cyrius.cyml`, `cyrius.lock`, `VERSION` and `src/` to `/usr/lib/varna`.
  The make/check/install steps were run offline (`unshare -rn`) on the
  published `varna-2.4.3-src.tar.gz`. The regenerated bundles are
  byte-identical to the shipped `dist/`, and all tests pass (119 + 74 + 35).
  **SHA256 verified** (`6ef0900a…`): computed from the downloaded release
  asset, and it matches the GitHub API asset digest and the release's
  `SHA256SUMS`.

## [1.0.7] - 2026-07-03 — gnoboot bootloader recipe (sovereign UEFI)

### Added

- **`marketplace/gnoboot.cyml`** — recipe for the sovereign UEFI bootloader
  (gnoboot 0.6.0, `BOOTX64.EFI`, replaces GRUB/systemd-boot). Builds via
  `CYRIUS_TARGET_EFI=1 cyrius build src/main.cyr build/BOOTX64.EFI` and installs
  the EFI to `/usr/lib/gnoboot/BOOTX64.EFI` — the path agnova's bootloader phase
  stages to the ESP. Added so agnova's `default_packages` base (now defaulting to
  the gnoboot bootloader) resolves it. Source `sha256` is a TODO pending
  gnoboot's github release asset (same honest state as the other pre-release
  `github_release` recipes; tolerated by `scripts/validate_recipes.py`).
- **Regenerated `dist/zugot.cyr`** (the consumable package-name index bazaar et
  al. pull via `zugot_names()`) — `sh scripts/gen-dist.sh`, 535 → **536** names
  (adds `gnoboot`). The `validate-recipes.yml` freshness gate requires this be
  committed alongside any recipe add/rename.

## [1.0.6] - 2026-07-03 — multi-line build-step delimiter normalization

### Changed

- **Multi-line build steps normalized from `"""` to `'''` (436 recipes).** All
  multi-line `pre_build`/`configure`/`make`/`check`/`install`/`post_install`
  blocks now use TOML triple-**single**-quote (`'''`, a *literal* string) instead
  of triple-**double**-quote (`"""`, a *basic* string). Rationale: shell build
  steps must be captured **verbatim** — `'''` is literal (no escape processing),
  so backslash line-continuations (`./configure \`), `$VAR`, and quotes round-trip
  intact, and it is robust on any spec-compliant TOML parser. This is also a hard
  fix for the current toolchain: the stdlib TOML parser (bayan ≤1.0.3) recognized
  only `'''` for multi-line strings, so every `"""` build step parsed to an *empty*
  string — takumi silently produced zero-payload `.ark` packages. Fixed at the
  parser in bayan 1.0.4 (adds `"""` support), but the sweep unblocks the producer
  chain immediately without waiting for the stdlib fold, and leaves recipes on the
  semantically-correct literal form. Pure delimiter normalization — no recipe body
  contained the other triple-delimiter, so parsed step content is byte-identical;
  verified end-to-end (takumi now captures e.g. attr `configure` = 78 B,
  esp32-agent `install` = 6338 B, previously 0).

## [1.0.5] - 2026-06-16

The **end-of-spring recipe sync** — a full upstream-version audit of the non-GitHub-hosted recipes, plus the deferred high-blast-radius majors. **86 recipes bumped** (desktops 40, base 31, edge 7, python 3, browser 2, ai/database/network 1 each), each SHA256 recomputed from the re-downloaded artifact — or taken from an upstream-signed checksum (`sha256sums.asc`, `.sha256`, Mozilla/go.dev manifests) for the kernel/firmware/firefox/gcc/Qt-sized artifacts. All 265 non-GitHub tarball recipes were checked against upstream across nine host-family batches (GNU, X.org, GNOME, kernel.org, freedesktop, GnuPG/SourceForge, and the smaller hosts + singletons), using directory listings, GNOME `cache.json`, git-forge `ls-remote`, SourceForge `best_release.json`, and per-host APIs. Even/odd development-version conventions were applied throughout (GNOME, GStreamer, Perl, WebKitGTK, gnupg) so no stable recipe was moved onto a devel branch.

Conservative calls at the milestone: OpenSSL held on the 3.5 LTS line (3.5.7, not 4.0.1), the Linux kernel on its 6.6 LTS pin (6.6.142), **gcc on the 15 series** (15.3.0, not 16.1.0), and **nettle on 3.10.2** (4.0 soname break declined). Opt-in majors taken: **lua 5.5.0** and **Qt6 6.11.1**. Recipes intentionally left un-bumped (proprietary/binary/rapid browsers, branch/commit-tracking sources, and the netfilter/XFCE listing recheck) are itemised in the batch notes below. Validator clean across all recipes.

### Non-GitHub upstream sweep — batch 1: GNU (ftp.gnu.org / savannah)

First batch of the non-GitHub tarball recipes (265 total, scraped from per-host directory listings rather than the GitHub tag method). Of 49 GNU-family recipes, 35 were already in sync. **6 low-risk leaf tools bumped**, each tarball downloaded, archive-checked, and SHA256 computed:

- **`binutils`** 2.46.0 → **2.46.1** (`e127a709…`). **`inetutils`** 2.6 → **2.8** (`57b3cf4f…`; upstream dropped the `.xz` tarball, URL moved to `.tar.gz`). **`mpc`** 1.3.1 → **1.4.1** (`91204cd3…`; `.gz`→`.xz`, docdir path updated). **`sed`** 4.9 → **4.10** (`b8e72182…`, docdir path updated). **`which`** 2.23 → **2.25** (`1cb83e4f…`). **`parted`** 1.9.0 → **3.7** (`008de575…`; recipe was on a very stale pin — deps verified for 3.7: `libuuid`, `device-mapper`, `readline` all present).

Deferred from this batch (need deliberate handling, not batch bumps):
- **`gcc` 15.2.0 → 16.1.0** — system compiler, highest blast radius. Major-version decision, to be done individually with a build pass.
- **`nettle` 3.10.2 → 4.0** — crypto lib; 4.0 is a new major (potential `libnettle`/`libhogweed` soname bump). Verify against `gnutls` before bumping.
- **`glibc`** `edge/glibc.cyml` 2.42 → 2.43 (align to the already-shipped `base/glibc.cyml` 2.43) — core, handle with the libc-careful path.
- **`coreutils` 9.10 → 9.11** — build applies a local `coreutils-9.10-agnos-dircolors.patch`; needs the patch re-cut/renamed for 9.11 first.
- **`autoconf2.13`** stays at **2.13** — intentional legacy pin (Firefox SpiderMonkey `js/src/`); the scraper matched the shared `autoconf/` dir (false positive).

### Spring recipe sync — capstone: deferred majors

Worked through the deferred high-blast-radius majors to close out the spring sync. **10 files bumped**, each SHA verified (gcc/lua/coreutils recomputed from re-downloaded tarballs; Qt6 from upstream `.sha256` companions; glibc-edge copied from the already-verified `base/glibc.cyml`):

- **`gcc`** 15.2.0 → **15.3.0** — held on the **gcc 15 series** (latest point release; libstdc++/libgcc ABI unchanged, no world rebuild) rather than jumping to 16.1.0. The hardcoded `15.2.0` in the `liblto_plugin.so` install symlink was updated in lockstep.
- **`lua`** 5.4.8 → **5.5.0** — opt-in language major (recipe carried no `5.4` path refs, so a clean version/url/sha bump).
- **Qt6** `qt6-base` / `qt6-declarative` / `qt6-tools` / `qt6-wayland` / `qt6-webengine` 6.10.3 → **6.11.1** — new feature series; URLs moved `/6.10/6.10.3/` → `/6.11/6.11.1/`, SHAs `d9594a31…` / `52e670f6…` / `8e61835a…` / `95788aa5…` / `679c66cc…`.
- **`coreutils`** (base + edge) 9.10 → **9.11** (`394024ed…`; the conditional `coreutils-9.x-agnos-dircolors.patch` reference — a file not present in-tree — was advanced to 9.11 for tidiness).
- **`glibc`** (edge) 2.42 → **2.43** — aligned `edge/glibc.cyml` to the already-shipping `base/glibc.cyml` 2.43.
- **`nettle`** kept at **3.10.2** (latest on the stable 3.10 line) — 4.0 deliberately not taken (would bump the `libnettle`/`libhogweed` soname and force a gnutls/consumer rebuild).

This marks the end of the spring recipe sync. Remaining un-bumped recipes are all by design: proprietary/binary or rapid-release browsers (`chromium`, `librewolf`, `vivaldi`, `nvidia-driver`, `nvidia-cuda-toolkit`), branch/commit-tracking sources (`x264` stable branch, `gn` commit, `gvisor` dated binary), and the `netfilter`/XFCE recipes whose listing pages need a targeted recheck.

### Non-GitHub upstream sweep — batch 9: toolchains + sweep closeout

Final singleton pass. **2 bumped**, SHA from canonical sources:
- **`go`** 1.26.2 → **1.26.4** (`1153d3d5…`; SHA from go.dev's release JSON; stays on the 1.26.x line). **`rust`** 1.95.0 → **1.96.0** (`b99ce16c…`; SHA from the upstream `.sha256` companion; `docdir` + `description` version strings updated in lockstep).
- In sync / frozen (at last upstream release): `duktape` 2.7.0, `json-c` 0.18, `itstool` 2.0.7, `libatasmart` 0.19, `mtdev` 1.1.7, `yasm` 1.3.0, `intltool` 0.51.0, `portaudio` 19.7.0, `libaio` 0.3.113, `less` 692.

**Non-GitHub upstream sweep — done.** Of 265 non-GitHub tarball recipes, ~80 were behind and bumped across batches 1–9 (every SHA256 recomputed from the re-downloaded artifact, or taken from an upstream-signed checksum for the multi-hundred-MB/GB artifacts); the rest were already current. The following are intentionally **not** auto-bumped and tracked for deliberate handling:

- **Major / blast-radius (need a build pass):** `gcc` 15.2.0 → 16.1.0 (system compiler), `nettle` 3.10.2 → 4.0 (soname), `lua` 5.4.8 → 5.5.0 (language major), `glibc` (edge) 2.42 → 2.43, `coreutils` 9.10 → 9.11 (local patch re-cut), Qt6 6.10.3 → 6.11.
- **Browsers / proprietary / pinned (deliberate, often binary):** `chromium` 147.x, `librewolf` 152.0-1 (Codeberg API exposes no artifact SHA — needs a ~600 MB hash), `vivaldi` 7.9.x (.deb), `nvidia-driver` 595.58.03, `nvidia-cuda-toolkit` 12.8.1 (`.run` installers).
- **Branch/commit-tracking (no semver pin):** `x264` (`stable` branch tarball), `gn` (Chromium build tool, commit-hash pinned), `gvisor` (dated `runsc` binary; a newer dated build exists).
- **Recheck (listing format didn't parse):** `netfilter` (`libmnl`/`libnftnl`/`nftables`), XFCE (`exo`/`libxfce4ui`/`libxfce4util`/`xfconf`) — likely already current.

### Non-GitHub upstream sweep — batch 8: singletons, part 2 (version-dir + git forges)

Second singleton pass — version-directory listings and git forges (bitbucket/gitlab/salsa/cgit). **8 bumped**, SHA verified:
- **`nodejs`** 24.15.0 → **24.16.0** (`2ff84a6d…`; stays on the 24.x LTS line). **`postgresql17`** 17.9 → **17.10** (`078a0351…`; latest 17.x). **`cmake`** 4.3.1 → **4.3.3** (`cba4bb7a…`; v4.4 has no stable tarball yet). **`extra-cmake-modules`** 6.25.0 → **6.27.0** (`f3b5af57…`). **`falkon`** 26.04.0 → **26.04.2** (`8f9a6e36…`). **`dropbear`** 2025.89 → **2026.91** (`defa9244…`). **`x265`** 4.1 → **4.2** (`40b1ea04…`). **`sqlite`** 3.53.0 → **3.53.2** (`588ad519…`; `sqlite-autoconf-3530200`).
- In sync: `nasm` 2.16.03, `audit` 4.0.2, `wpa-supplicant` 2.11, `xmlto` 0.0.29, `libdvdread` 7.0.1, `libplacebo` 7.360.1, `tree` 2.3.2, `iso-codes` 4.20.1, `wireguard-tools` 1.0.20260223.

### Non-GitHub upstream sweep — batch 8: singletons, part 1 (flat-listing hosts)

First pass over the ~61 single-host recipes — the flat directory-listing tarball hosts (cairographics, xiph/osuosl, curl.se, alsa-project, gimp, ffmpeg, samba, busybox, astron, webkitgtk, …). **9 packages bumped (10 files)**, SHA verified:
- **`alsa-lib`** 1.2.15.3 → **1.2.16.1** (`f740db7f…`). **`alsa-utils`** 1.2.15.2 → **1.2.16** (`092399d5…`). **`busybox`** 1.37.0 → **1.38.0** (`34f9ea6f…`). **`cairomm`** 1.19.0 → **1.19.1** (`06881a01…`). **`curl`** (base + edge) 8.19.0 → **8.20.0** (`63fe2dc1…`). **`ffmpeg`** 8.1 → **8.1.1** (`b6863add…`). **`file`** 5.47 → **5.48** (`ed146568…`). **`rsync`** 3.4.1 → **3.4.4** (`bd88cf82…`). **`webkit2gtk-4.1`** 2.52.3 → **2.52.4** (`cf4076a1…`; held on the stable even-minor 2.52 line — 2.53.x is WebKitGTK's dev branch).
- In sync: `cairo` 1.18.4, `pixman`, `flac`, `libogg`, `libvorbis`, `babl`, `gegl`, `ncurses`, `openssh`, `pkgconf`, `ruby`, `sudo`, `libtiff`, **`perl` 5.42.2** (the 5.43.x the raw listing showed is Perl's odd-minor dev series).
- Deferred: **`lua` 5.4.8 → 5.5.0** — 5.5 is a new language major with API changes; many recipes depend on the 5.4 ABI, so it needs the careful/major treatment. **`less`** — listing format didn't parse, needs a targeted recheck.

### Non-GitHub upstream sweep — batch 7: small host families

~40 recipes across codeberg, sourcehut, Python.org, pwmt, Qt, sourceware, XFCE, Mozilla, netfilter. **16 bumped**, SHA verified (firefox SHA from Mozilla's signed `SHA256SUMS`; the rest recomputed from re-downloaded artifacts):
- **git forges:** `foot` 1.26.1 → **1.27.0** (`d1e1d04c…`), `seatd` 0.9.2 → **0.9.3** (`302564d5…`), `scdoc` 1.9.7 → **1.11.4** (`e1a9c200…`). (fcft, fuzzel, tllist, imv, greetd in sync.)
- **Python.org:** `python` + `python3.13` + `python3.13t` 3.13.13 → **3.13.14** (`639e4324…`), `python3.14` 3.14.4 → **3.14.6** (`143b1ddd…`). (python3.12 in sync.)
- **pwmt/zathura:** `zathura` 2026.03.27 → **2026.05.20** (`e2e6dc69…`); plugins moved off semver onto upstream's CalVer — `zathura-djvu` 0.2.11 → **2026.05.10** (`a0815efe…`), `zathura-pdf-poppler` 0.3.4 → **2026.05.10** (`364c3863…`), `zathura-ps` 0.2.9 → **2026.02.03** (`b3556ff2…`). (girara in sync.)
- **sourceware:** `lvm2` + `device-mapper` (shared LVM2 tarball) 2.03.39 → **2.03.41** (`d58011b8…`). (elfutils, bzip2[frozen] in sync.)
- **Mozilla:** `nspr` 4.38.2 → **4.39** (`bbd02ee8…`), `nss` 3.122.1 → **3.125** (`1ad541f1…`; `NSS_3_125_RTM`), `firefox` 149.0.2 → **152.0** (`5e5f9acb…`).

Deferred from this batch:
- **`librewolf`** 149.0.2-2 → **152.0-1** — confirmed behind (tracks Firefox), but Codeberg's generic-package API doesn't expose the artifact SHA256; needs a ~600 MB source download to hash. Next pass.
- **Qt6** (`qt6-base`/`-declarative`/`-tools`/`-wayland`/`-webengine`) on 6.10.3 (latest 6.10.x) — a **6.11** series is out; moving 5 large submodules (incl. webengine) is a deliberate feature-branch decision, not a batch bump.
- **netfilter** (`libmnl`/`libnftnl`/`nftables`) and **XFCE** (`exo`/`libxfce4ui`/`libxfce4util`/`xfconf`) — listing pages didn't yield parseable version links (JS/format/transient server issues); need a targeted re-check (likely already current).

### Non-GitHub upstream sweep — batch 6: GnuPG + SourceForge

- **GnuPG** (7 recipes, gnupg.org listings): **4 bumped**, SHA verified — **`gnupg`** 2.5.18 → **2.5.20** (`6461266e…`; stays on the recipe's existing 2.5 dev train), **`gnutls`** 3.8.12 → **3.8.13** (`ffed8ec1…`, latest 3.8.x patch), **`libgpg-error`** 1.59 → **1.61** (`7a85413f…`), **`libksba`** 1.6.8 → **1.8.0** (`296b9db9…`). `libassuan`, `libgcrypt`, `npth` in sync.
- **SourceForge** (10 recipes, `best_release.json`): **all in sync** — `e2fsprogs` 1.47.4, `libpng` 1.6.58, `procps-ng` 4.0.6, `psmisc` 23.7, `giflib` 6.1.3, `djvulibre` 3.5.29 all current. `unzip` 6.0 / `zip` 3.0 (Info-ZIP) and `lame` 3.100 are upstream-frozen (no releases in years) — left as-is.

### Non-GitHub upstream sweep — batch 5: freedesktop.org

24 freedesktop-family recipes — gitlab.freedesktop.org projects checked via `git ls-remote --tags`, the rest by directory listing. 13 in sync. **11 bumped**, SHA verified:
- **`fontconfig`** 2.17.1 → **2.18.1** (`2300f3db…`). **`libinput`** 1.31.1 → **1.31.3** (`b6749bf6…`). **`wayland-protocols`** 1.48 → **1.49** (`ec4c8f74…`). **`wlroots`** 0.20.0 → **0.20.1** (`e9e699a0…`). **`dbus-glib`** 0.100.2 → **0.114** (`c09c5c08…`). **`libdrm`** 2.4.131 → **2.4.134** (`ac5e74d1…`). **`mesa`** 26.0.5 → **26.1.2** (`bac2bca9…`; newest stable branch). **`poppler`** 26.04.0 → **26.06.0** (`4cb4e5a3…`).
- **GStreamer** `gstreamer` / `gst-plugins-base` / `gst-plugins-good` 1.28.2 → **1.28.4** (`f5adc7e8…` / `a898afd5…` / `c825ea73…`). Held on the **stable even-minor 1.28 line** — the 1.29.x the raw listing surfaced is GStreamer's development branch (same even/odd convention as GNOME).

### Non-GitHub upstream sweep — batch 4: kernel.org

21 kernel.org-family recipes (direct listings + version-subdir parents for cryptsetup/util-linux; Linux kept on its **6.6 LTS pin**, not jumped to a newer series). **11 files bumped** across 8 packages:
- **`git`** 2.53.0 → **2.54.0** (`f6891623…`). **`kbd`** 2.9.0 → **2.10.0** (`6e5ca4f8…`). **`man-pages`** 6.17 → **6.18** (`c934fadc…`). **`iproute2`** (base + edge) 6.19.0 → **7.1.0** (`fd9fa1b9…`; upstream moved to the 7.x line). **`util-linux`** (base) 2.42 → **2.42.2** (`03a05d3a…`; `v2.42/` dir preserved).
- **Linux kernel LTS patch** 6.6.134 → **6.6.142** across `base/linux.cyml`, `edge/kernel-edge.cyml`, `base/linux-api-headers.cyml` (hardcoded `6.6.134-agnos`/`-edge` boot + module-dir strings updated in lockstep). **`linux-firmware`** 20260410 → **20260519** (`.xz`, `b14e7197…`) and **`amd-ucode`** 20260410 → **20260519** (`.gz`, `b2929856…`). The kernel and firmware SHA256s were taken from kernel.org's signed `sha256sums.asc` rather than re-downloading the multi-hundred-MB / ~1 GB artifacts.
- In sync (incl. intentional pins): `iwd`, `kmod`, `libcap`, `bluez`, `iw`, `cryptsetup` (both v2.7/v2.8), `edge/util-linux` (latest 2.40.x on its pinned series).

### Non-GitHub upstream sweep — batch 3: GNOME (download.gnome.org)

29 GNOME-family recipes, checked via each package's `cache.json` with GNOME's even/odd + `<90`-minor dev-version rules applied (so stable recipes never jump onto a devel train — `gtk+ 3.94`, `pango 1.90`, `gtkmm 4.x` previews correctly excluded). 23 in sync. **6 micro bumps**, SHA verified:
- **`at-spi2-core`** 2.60.0 → **2.60.4** (`1a1f5ba9…`). **`atkmm`** 2.36.3 → **2.36.4** (`19cd0758…`). **`glib`** 2.88.0 → **2.88.1** (`51ab804c…`). **`gtk4`** 4.22.2 → **4.22.4** (`51bd9f60…`). **`gtkmm3`** 3.24.10 → **3.24.11** (`19e383c8…`). **`librsvg`** 2.62.1 → **2.62.3** (`7eb449b2…`).

### Non-GitHub upstream sweep — batch 2: X.org

20 X.org-family recipes (www.x.org / xorg.freedesktop.org listings); 18 in sync. **2 bumped**, SHA verified:
- **`libxi`** 1.8.2 → **1.8.3** (`7ad60056…`). **`xwayland`** 24.1.10 → **24.1.12** (`6df02c51…`).

## [1.0.4] - 2026-06-16

A version-sync release. **40 recipes bumped** across four passes, each SHA256 recomputed from the re-downloaded upstream artifact (archive type checked; no placeholder hashes): (1) a drift sweep of the locally checked-out `MacCracken/*` projects against their recipes; (2) completion of the **SecureYeoman 0.5.3** set across all six variants, with a `GPL-3.0-only` → **`AGPL-3.0-only`** license correction (upstream is GNU AGPLv3); (3) a **full-tree third-party sync** — all 563 recipes scanned via `git ls-remote --tags`, then de-noised against authoritative `releases/latest` (the raw tag scan threw ~39 false positives from junk historical tags); and (4) a deliberate pass over the high-blast-radius majors. **OpenSSL was held on the 3.5 LTS line** (3.5.6 → 3.5.7) rather than taking the 4.0.1 `SHLIB_VERSION` 3 → 4 ABI break. Per-category breakdown: desktops 12, base 8, ai 8, marketplace 9, edge 2, browser 1. Validator clean across all recipes. (The ~281 non-GitHub upstream packages — gnu.org, gnome, x.org, kernel.org, freedesktop — were not version-checked this cycle; they need per-host scraping and are slated for a follow-up sweep.)

### marketplace — drift sweep (local repos → recipes, SHA verified)

Sweep of the locally checked-out `MacCracken/*` projects against their marketplace recipes (`VERSION` / git tag / CHANGELOG cross-checked, then each repo's GitHub `releases/<tag>` confirmed to publish the asset). **9 recipes bumped**, each SHA256 downloaded and recomputed against the upstream release asset (matched the published `SHA256SUMS` / `.sha256` companion). Full field audit per recipe — a license error surfaced and was fixed (see below). Validator clean.

- **`base/cyrius.cyml`** + **`marketplace/cyrius.cyml`** 6.2.11 → **6.2.12** (`cyrius-6.2.12-x86_64-linux.tar.gz`, `ff2f05eb…`; both bumped in lockstep).
- **`itihas.cyml`** 2.3.4 → **2.3.5** (bare `itihas` asset = `build/itihas`, `527e9283…`).
- **`shakti.cyml`** 0.6.2 → **0.7.0** (`shakti-0.7.0-x86_64-linux`, `332e212f…`; upstream 0.x releases flagged pre-release, so `releases/latest` lags — confirmed against the explicit `0.7.0` release). Header verification note advanced 0.6.2 → 0.7.0.
- **`sigil.cyml`** 3.7.14 → **3.7.16** (`sigil-3.7.16.tar.gz`, `236dc72a…`).

### SecureYeoman 0.5.0 → 0.5.3 + license fix (AGPL)

- All five **`marketplace/secureyeoman*.cyml`** recipes 0.5.0 → **0.5.3**, SHA verified per variant: main/primary `secureyeoman-0.5.3-linux-x64` (`678c0576…`); agent/lite `secureyeoman-0.5.3-agent-linux-x64` (`a4d55c93…`); sqlite `secureyeoman-0.5.3-sqlite-linux-x64` (`0146caa3…`). Hardcoded `release_asset` + install-script asset names advanced 0.5.0 → 0.5.3 in the main and primary recipes.
- **`edge/secureyeoman-edge.cyml`** 0.5.0 → **0.5.3** (`secureyeoman-0.5.3-edge-linux-x64`, `57db4048…`) — caught in the full-tree sweep; this variant lives in `edge/` and was missed by the initial marketplace pass. License field here was already `AGPL-3.0-only`.
- **License corrected `GPL-3.0-only` → `AGPL-3.0-only`** on all five. Upstream `LICENSE` is GNU AGPLv3, and `package.json` / README both declare `AGPL-3.0-only` (a commercial dual-license is offered separately). The prior `GPL-3.0-only` field was wrong.

### Third-party version sync — full-tree sweep (SHA verified, deps re-checked)

Swept all 563 recipes against upstream. GitHub-sourced recipes (282) checked via `git ls-remote --tags`, then **de-noised against authoritative `releases/latest`** — the raw tag scan threw ~39 false positives from junk historical tags (`curl-7_19_4`, `FIPS_098_TEST_1`, `twitter-20100825`, stale CalVer). 32 confirmed behind; **22 low-risk/fast-moving bumped here**, each tarball downloaded, archive-type-checked, and SHA256 recomputed. Major base/system bumps (openssl, elogind, llvm, firecracker) and brave/aquamarine deferred to deliberate per-recipe passes.

- **base** — `abseil-cpp` 20260107.1 → **20260526.0** (`6e1aee53…`). `cbindgen` 0.29.2 → **0.29.4** (`9b5757e9…`). `iana-etc` 20260511 → **20260612** (`f12153a2…`). `protobuf` 35.0 → **35.1** (`22775f93…`).
- **desktops** — `fmt` 12.1.0 → **12.2.0** (`a2f4a8d5…`). `graphite2` 1.3.14 → **1.3.15** (`c6bc8b42…`). `harfbuzz` 14.2.0 → **14.2.1** (`a54a5d8e…`). `hwdata` 0.407 → **0.408** (`ac7c34ef…`). `kitty` 0.47.0 → **0.47.4** (`85c21929…`). `libde265` 1.1.0 → **1.1.1** (`fd48a927…`). `libheif` 1.22.2 → **1.23.0** (`4c9182b1…`). `libxkbcommon` 1.13.1 → **1.13.2** (`acc4d5f7…`). `msgpack-c` 6.1.0 → **7.0.1** (`2d80f190…`; release-tag scheme `c-7.0.1`). `pugixml` 1.15 → **1.16** (`357bcab8…`).
- **ai** — `fuse-overlayfs` 1.16 → **1.17** (`cefffecf…`). `runc` 1.4.2 → **1.4.3** (`e0a89f9e…`). `huggingface-hub-cli` 1.16.4 → **1.19.0** (`a2a89bf5…`). `jupyter-server` 2.18.2 → **2.19.0** (`08bca832…`). `ollama` 0.24.0 → **0.30.8** (`9f353130…`). `python-transformers` 5.9.0 → **5.12.1** (`c27e47bc…`). `vllm` 0.21.0 → **0.23.0** (`a32a008b…`). `rocm` 7.2.2 → **7.2.4** (`a80fc166…`). System-level deps (`python`, `glibc`, `go`, `pytorch`, `numpy`, `cmake`) unchanged across these bumps — pip-level deps resolve at build time.

### Major / high-blast-radius bumps (worked individually, SHA verified)

- **OpenSSL 3.5.6 → 3.5.7** (`base/openssl.cyml` + `edge/openssl.cyml`, SHA `a8c0d28a…`). Stayed on the **3.5 LTS line** rather than jumping to the newly-released 4.0.1: 4.0 bumps `SHLIB_VERSION` 3 → 4 (`libcrypto.so.3` → `.so.4`), a hard ABI break requiring a coordinated rebuild of every OpenSSL consumer. 3.5.7 is a drop-in patch (soname unchanged), supported to 2030. License `Apache-2.0` and `./config` unchanged.
- **elogind 255.25 → 257.16** (`desktops/elogind.cyml`, SHA `3c814640…`). Major series jump; verified the recipe's only meson flag (`-Dcgroup-controller=elogind`) still exists in 257.16's `meson_options.txt`, and deps (`dbus`, `polkit`, `linux-pam`) + `LGPL-2.1-only` license unchanged.
- **llvm 22.1.6 → 22.1.8** (`base/llvm.cyml`, SHA `922f1817…`) — patch within 22.1.x, cmake build unchanged.
- **firecracker 1.15.1 → 1.16.0** (`base/firecracker.cyml`, SHA `bd04e269…`) — binary release tarball; install uses version-wildcard globs, no build change.
- **brave 1.91.64 → 1.91.172** (`browser/brave.cyml`, SHA `3621fd7b…`) — same 1.91 line.
- **aquamarine 0.11.0 → 0.12.1** (`desktops/aquamarine.cyml`, SHA `80120257…`) — Hyprland backend lib, cmake build unchanged.

### Not bumped — flagged

- **`varna.cyml`** stays at **1.0.0**: 2.0.0 is the in-progress Cyrius port (local CHANGELOG dated 2026-06-16) and is **not yet tagged or released** on GitHub — only the 1.0.0 release exists and it ships no assets. Revisit once the 2.0.0 Cyrius-port release with a `source`-resolvable artifact is published.
- **`agnos-edge-agent.cyml`** stays at **2026.3.11** (empty SHA + TODO): upstream `agnosticos` is at 2026.3.31, but that release ships only OS images (`.iso`/`.img`) — no `agnos-edge-agent-*.tar.xz` asset — and the tag dropped its `v` prefix. Pending a published agent artifact, not a missed sync.
- **`network/libnl.cyml`** stays at **3.12.0** — tag-scan false positive: upstream's latest release tag `libnl3_12_0` *is* 3.12.0 (already in sync).
- **`vulkan-headers` / `vulkan-loader`** (1.4.352): tag-scan saw 1.4.354 but neither repo publishes a GitHub "latest" release (SDK-tagged). Needs a manual Vulkan-SDK-tag check — left for a per-SDK pass.

## [1.0.3] - 2026-06-15

A maintenance / drift-cleanup release, roughly three weeks after 1.0.2. Drift was re-detected across all 112 GitHub-sourced `MacCracken/*` recipes via `git ls-remote --tags`, then **confirmed against each repo's authoritative `releases/latest`** (tag-sorting alone was unreliable — several repos still carry stale CalVer tags that sort above their current semver). **35 recipes bumped**, each with its SHA256 verified against the upstream release asset (GitHub-published asset `digest:` cross-checked against the `.sha256` / `SHA256SUMS` companion). Dependency, license, and field audits run per recipe; the two major bumps (`mabda` 2→3, `szal` 1→2) cross-checked against upstream manifests — no new deps. Validator clean across all recipes.

### Cyrius toolchain bump — 6.0.3 → 6.2.11

- **`base/cyrius.cyml`** and **`marketplace/cyrius.cyml`** 6.0.3 → **6.2.11**. Tarball SHA256 `bed1a7e3…` verified two ways (GitHub asset digest + the upstream `cyrius-6.2.11-x86_64-linux.tar.gz.sha256` companion). Install steps unchanged — the 6.x binary set (`cycc`, `cyrius`, `ark`, `cybs`, `cyaudit`, `cyrius-lsp`, …) is stable. The v6.0.x `cc5`/`cyrc` back-compat symlinks are retained pending confirmation that upstream has retired the legacy consumers (the install creates them itself, so they are harmless; flagged for the next pass).

### base — version bumps (SHA verified)

- **`base/agnos-kernel.cyml`** + **`marketplace/agnos-kernel.cyml`** 1.35.3 → **1.45.10** (`agnos-1.45.10-src.tar.gz`, `d14af566…`).
- **`base/bazaar.cyml`** 1.0.1 → **1.0.2** (`bazaar-1.0.2-src.tar.gz`, `81c5a383…`). Tracks the zugot 1.0.3 tag.
- **`base/cyim.cyml`** 1.7.1 → **1.7.3** (`cyim-1.7.3-x86_64-linux.tar.gz`, `916e046e…`).
- **`base/kybernet.cyml`** + **`marketplace/kybernet.cyml`** 1.2.1 → **1.3.4** (`kybernet-1.3.4-src.tar.gz`, `a72ea8a8…`).
- **`base/owl.cyml`** 1.3.6 → **1.4.0** (`owl-1.4.0-x86_64-linux.tar.gz`, `3382b683…`).

### marketplace — version bumps (SHA verified)

- **`abaco.cyml`** 2.2.4 → **2.3.0** (`5951277c…`). **`aegis.cyml`** 1.0.0 → **1.0.1** (`450a424a…`). **`agnoshi.cyml`** 1.3.3 → **1.7.0** (`agnsh-1.7.0-x86_64-linux`, `9690f65e…`; stale ship-date narrative in the header trimmed). **`agnostik.cyml`** 1.2.2 → **1.3.1** (`0772c085…`). **`agnosys.cyml`** 1.2.7 → **1.4.3** (`578eddd3…`).
- **`ai-hwaccel.cyml`** 2.2.6 → **2.3.12** (`9c04f276…`). **`argonaut.cyml`** 1.7.0 → **1.8.3** (`140d3517…`). **`avatara.cyml`** 2.3.0 → **2.7.2** (`dc5b6307…`). **`bote.cyml`** 2.7.2 → **2.7.6** (`f4019947…`). **`daimon.cyml`** 1.2.3 → **1.2.9** (`b46a0775…`).
- **`itihas.cyml`** 2.2.0 → **2.3.4** (`a3f7d846…`). **`kavach.cyml`** 3.2.1 → **3.4.2** (`0df872cf…`). **`libro.cyml`** 2.6.3 → **2.7.4** (`ad1ebb07…`). **`majra.cyml`** 2.4.4 → **2.4.7** (`9169894d…`). **`patra.cyml`** 1.9.5 → **1.11.2** (`08bcfa8d…`).
- **`phylax.cyml`** 1.1.1 → **1.2.0** (`be856115…`). **`sigil.cyml`** 3.4.3 → **3.7.14** (`sigil-3.7.14.tar.gz`, `514640bd…`). **`t-ron.cyml`** 2.1.4 → **2.1.6** (`5785bced…`). **`vidya.cyml`** 2.7.1 → **2.7.3** (`471e7832…`). **`yukti.cyml`** 2.2.3 → **2.2.5** (`5ded3ea4…`).
- **`nous.cyml`** 1.2.5 → **1.2.6** (`dec324f0…`); hardcoded `release_asset` version advanced 1.2.5 → 1.2.6.

### marketplace — major bumps (deps cross-checked, SHA verified)

- **`mabda.cyml`** 2.5.0 → **3.2.2** (`mabda-3.2.2-src.tar.gz`, `91cf4e5f…`). Upstream `cyrius.cyml` declares no external runtime deps (vendored Cyrius modules) — recipe `runtime=[]` / `build=["cyrius"]` unchanged.
- **`szal.cyml`** 1.1.0 → **2.0.0** (`ec777223…`). `release_asset = "source"` resolves to the GitHub auto-generated source archive (`/archive/refs/tags/2.0.0.tar.gz`) — confirmed by matching the prior 1.1.0 SHA to that artifact, not the `-src.tar.gz` asset or the crates.io checksum. Upstream `Cargo.toml` has no dependencies — recipe unchanged.

### marketplace — asset-shape fixes (bare → versioned binary)

Upstream stopped shipping the bare `<name>` release asset; the latest releases publish only `<name>-<version>-x86_64-linux`. `release_asset` switched to the `<name>-*-x86_64-linux` glob and the install step rewritten to locate the binary by glob (`find … -name '<name>-*-x86_64-linux'`):

- **`hisab.cyml`** 2.2.0 → **2.6.6** (`32ba0fe4…`). **`hoosh.cyml`** 2.0.0 → **2.4.6** (`b0d9e6b5…`). **`nein.cyml`** 1.5.1 → **1.5.3** (`06d62880…`).
- **`shakti.cyml`** → **0.6.2** (`bff63c2f…`). Supersedes the staged 0.4.0 edit (which carried the stale 0.2.2 binary's hash and a `# TODO` blocking install). The bare `shakti` asset is gone; switched to the versioned glob with a verified SHA, so install is no longer blocked. Note: upstream 0.x tags are all flagged pre-release.

## [1.0.2] - 2026-05-27

A maintenance / drift-cleanup release. P(-1)-style version audit roughly a month after 1.0.1, focused on the fast-moving AGNOS-native (MacCracken/\*) ecosystem. Drift was detected for every GitHub-sourced recipe via `git ls-remote --tags` (no REST rate limit) and confirmed against each repo's authoritative `releases/latest`; SHA256 for every bump was verified against the release asset digest (GitHub-published `digest:` / `SHA256SUMS`). The Cyrius toolchain bumped 5.7.25 → 6.0.3 (binary renames). New `marketplace/patra` recipe. A second pass extended the audit to third-party GitHub recipes: 53 libraries bumped to current releases with download-verified SHAs (only `brave` left untouched, on a release-channel mismatch). `noted-issues-bazaar-finds.md` retired. Validator clean across all 563 recipes.

### Cyrius toolchain bump — 5.7.25 → 6.0.3 (2026-05-27)

- **`base/cyrius.cyml`** and **`marketplace/cyrius.cyml`** 5.7.25 → **6.0.3**. Tarball SHA256 verified (`8a49fb40…`) two ways: GitHub asset digest and the upstream `cyrius-6.0.3-x86_64-linux.tar.gz.sha256` companion file. **6.0.0 renamed the toolchain binaries** — install steps were rewritten to match (the old script referenced `bin/cc5`/`bin/cyrc` which no longer exist and would have failed):
  - `cc5` → **`cycc`** (main compiler); `cc5_aarch64` → **`cycc_aarch64`** (cross-compiler).
  - `cyrc` → **`cybs`** (build-script tool).
  - New tools installed: `cyaudit`, `cyrius-lsp` (guarded with `[ -f ]` so a future minor that renames/drops one fails soft; the core compiler/build/ark set stays unconditional).
  - Retired binaries no longer installed: `cyrc`, and the `cyrius-init/repl/port` shims are now installed only when present.
  - **v6.0.x back-compat symlinks** added (`cc5 → cycc`, `cyrc → cybs`), mirroring upstream's own installer; to be dropped at the 6.1 bump when upstream retires them.
  - Stdlib install made recursive (6.x nests subdirs, e.g. `lib/unicode/`); module count 65 → 88. `asm` seed install switched to `install -Dvm755` so its parent dir is created.
- **`base/kybernet.cyml`** header comment `cc5 toolchain` → `cycc toolchain`.

### base — version bumps (SHA verified)

- **`base/agnos-kernel.cyml`** 1.26.1 → **1.35.3** (`agnos-1.35.3-src.tar.gz`, `d7b95d2c…`).
- **`base/bazaar.cyml`** 1.0.0 → **1.0.1** (`bazaar-1.0.1-src.tar.gz`, `d755ce58…`).
- **`base/cyim.cyml`** 1.2.1 → **1.7.1** (`cyim-1.7.1-x86_64-linux.tar.gz`, `85a19aba…`).
- **`base/owl.cyml`** 1.1.9 → **1.3.6** (`owl-1.3.6-x86_64-linux.tar.gz`, `0212b066…`).
- **`base/kybernet.cyml`** 1.0.2 → **1.2.1** (`kybernet-1.2.1-src.tar.gz`, `96d3f18f…`).

### marketplace — version bumps (SHA verified)

- **`nous.cyml`** 1.1.1 → **1.2.5**. Asset shape changed: 1.2.x ships a bare prebuilt binary (`nous-1.2.5-x86_64-linux`), not a tarball. `release_asset` and install rewritten to glob the bare binary; stale `rust` tag → `cyrius`. SHA `3d3b61d6…`.
- **`agnos-kernel.cyml`** 1.26.1 → **1.35.3** (`d7b95d2c…`).
- **`abaco.cyml`** 2.2.0 → **2.2.4** (`d759f0d1…`).
- **`agnoshi.cyml`** 1.3.1 → **1.3.3** (`918659a2…`). Recipe was "staged" against a not-yet-cut release with a placeholder note pointing at the v1.0.0 hash; the v1.3.3 release is now live, so the SHA is real and the staging comments were removed.
- **`agnostik.cyml`** 1.0.0 → **1.2.2** (`fa572a58…`).
- **`agnosys.cyml`** 1.0.2 → **1.2.7** (`52b91f12…`).
- **`ai-hwaccel.cyml`** 2.0.0 → **2.2.6** (`71fff27e…`).
- **`argonaut.cyml`** 1.5.0 → **1.7.0** (`c5c1e733…`).
- **`bote.cyml`** 2.5.1 → **2.7.2** (`3ec38609…`).
- **`daimon.cyml`** 1.1.4 → **1.2.3** (`71aea9ea…`).
- **`kavach.cyml`** 3.0.0 → **3.2.1** (`0d0841e8…`).
- **`kybernet.cyml`** 1.0.2 → **1.2.1** (`96d3f18f…`).
- **`libro.cyml`** 2.0.5 → **2.6.3** (`34ac5044…`).
- **`majra.cyml`** 2.4.1 → **2.4.4** (`5e37340b…`).
- **`nein.cyml`** 1.0.0 → **1.5.1** (`b540b9be…`).
- **`phylax.cyml`** 1.0.0 → **1.1.1** (`fc694a51…`).
- **`sigil.cyml`** 2.9.4 → **3.4.3** (`13f39680…`).
- **`t-ron.cyml`** 2.0.0 → **2.1.4** (`3b9e5c1d…`).
- **`yukti.cyml`** 2.1.1 → **2.2.3** (`cd07fe59…`). (The `2.2.4` git tag is not a published release; tracked `releases/latest` = 2.2.3.)

**release_asset shape fix — bare → versioned binary:** `ai-hwaccel`, `bote`, `kavach`, `phylax`, `t-ron` upstream renamed their release binary from a bare `<name>` to `<name>-<version>-x86_64-linux`. `release_asset` changed to the `<name>-*-x86_64-linux` glob and the install line to `install -Dm755 <name>-*-x86_64-linux …`.

### SecureYeoman — CalVer → semver, build-from-source → prebuilt binary

The six SecureYeoman recipes were on the abandoned alpha CalVer scheme (`2026.3.x`, with the `version` field already drifted to `2026.3.28` while headers said `2026.3.18`), carried empty `# TODO` SHAs, and built from source (Bun/npm; Go for edge) in a flow that no longer matches upstream. Upstream dropped CalVer (it didn't match release frequency) and now publishes semver **0.5.0** as **prebuilt signed binaries** (per-platform, `.sig`/`.cert` + `SHA256SUMS`; backend rewritten to Rust, Cyrius port pending → v1). All six bumped to **0.5.0** and reworked to install the prebuilt binary directly (`pre_build`/`make`/`check` cleared, `build` deps emptied, real SHAs populated). The icon and `.env.example` install steps were dropped (those assets are not in the release); inline `.desktop` entries and systemd/init units are preserved. Binary mapping:

- **`secureyeoman.cyml`** (flagship) + **`secureyeoman-primary.cyml`** → `secureyeoman-0.5.0-linux-x64` (`2ecfcb60…`; primary sets `SY_ROLE=primary`).
- **`secureyeoman-agent.cyml`** + **`secureyeoman-lite.cyml`** → `secureyeoman-0.5.0-agent-linux-x64` (`9e306a41…`).
- **`secureyeoman-sqlite.cyml`** → `secureyeoman-0.5.0-sqlite-linux-x64` (`3c985759…`).
- **`edge/secureyeoman-edge.cyml`** → `secureyeoman-0.5.0-edge-linux-x64` (`ef5e2412…`); AGPL-3.0-only retained.

### Added

- **`marketplace/patra.cyml`** — patra **1.9.5**, "the sovereign database": embedded SQL/structured storage for Cyrius (B-tree, WAL, paged I/O, JSONL). GPL-3.0-only. Modeled on the agnosys/agnostik library template (ships the source tree to `/usr/lib/patra/`; downstream consumers use `[deps.patra]` git deps). Builds with `cyrius`; pulls the `sakshi` test lib as a build-time git dep. SHA verified against `patra-1.9.5-src.tar.gz` (`a0865463…`).

### Language updates — Rust → Cyrius port

- **`marketplace/aegis.cyml`** 0.1.0 → **1.0.0**. Upstream ported the security daemon from Rust to Cyrius and now ships a prebuilt static binary. Header `Lib: aegis = "0.1.0" in Cargo.toml` → Cyrius line; `groups`/`tags` `rust` → `cyrius`; `release_asset` `aegis-*-linux-amd64.tar.gz` (never matched) → `aegis-*-x86_64-linux`; build `cargo build`/`cargo test` → none (prebuilt); `build = ["rust"]` → `[]`; install switched from `target/release/aegis` to the prebuilt binary (systemd unit preserved). SHA populated — was an empty `# TODO` (`43bdf813…`).

### Placeholder SHA population (`sha256 = ""` backlog)

Swept the 76 recipes carrying an empty `sha256 = ""  # TODO`. **48 are now populated** with verified hashes:

- **46 `release_asset = "source"` recipes** got the sha256 of their pinned tag's GitHub source archive (tag located via `git ls-remote`, `archive/refs/tags/<tag>.tar.gz` downloaded + hashed). This also resolves the three source-only recipes whose versions were bumped earlier this release — `goonj` 1.1.1→1.4.3, `naad` 1.0.0→1.2.5, `mastishk` 1.0.0→1.1.0 — which now carry real SHAs rather than `# TODO`.
- **`vidya`** 2.7.1 — `vidya-2.7.1-src.tar.gz` (unambiguous `*-src.tar.gz` match).
- **`photisnadi`** — `release_asset` pinned to the exact `photisnadi-202603181-linux-x64.tar.gz` (the prior `*-linux-x64.tar.gz` glob also matched the `-server` build), SHA populated.

**28 remain empty — no verifiable artifact exists yet**, grouped by cause:
- *No published release/tag (unscaffolded):* `abacus`, `aethersafha`, `agnostic`, `mela`, `murti`, `salai`, `samay`, `seema`, `takumi`, `tanur`.
- *Release exists but ships no downloadable asset* (the recipe's `*-linux-amd64.tar.gz` glob matches nothing upstream): `aequi`, `agnosai`, `bullshift`, `delta`, `jalwa`, `kiran`, `mneme`, `nazar`, `rahd`, `selah`, `shruti`, `sutra`, `tarang`, `tazama`, `vidhana`.
- *Version/asset mismatch:* `rasa` (the 2026.3.23 release ships only `2026.3.18`-named assets), `stiva` (recipe `2.0.0` is ahead of upstream max `1.0.0`), `edge/agnos-edge-agent` (pinned `agnos-edge-agent-*.tar.xz` absent from the agnosticos release). These need an upstream fix or a recipe decision, not a hash.

### Removed

- **`noted-issues-bazaar-finds.md`** — the bazaar cross-reference audit doc. All issues it tracked are resolved: the two remaining unresolved deps (`pycups`, `pycurl`) now exist in `ai/`; the filename≠name cases were fixed (files renamed to `base/pip.cyml`, `base/npm.cyml`); validator is clean against bazaar. Its four references were redirected to CLAUDE.md §Naming Conventions (`CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `docs/adr/0003-naming-conventions.md`).

### Audit notes — flagged, no change

- **`marketplace/stiva.cyml`** — recipe declares `2.0.0` but upstream's max tag and `releases/latest` are both `1.0.0`. The recipe is *ahead* of upstream; left untouched (downgrading is riskier than the discrepancy) pending clarification of whether 2.0.0 was anticipated.
- **`edge/agnos-edge-agent.cyml`** — pins `agnosticos` asset `agnos-edge-agent-2026.3.11.tar.xz`, which does not exist in the current `2026.3.31` release (assets are full-OS images + `agnos-linux-*.tar.gz`). SHA was already an empty `# TODO`; recipe needs an upstream fix to identify the edge-agent asset.

### Third-party — version bumps (SHA verified by tarball download)

A `git ls-remote` sweep of the 156 non-MacCracken GitHub-sourced recipes, de-noised to genuine stable releases and confirmed against each repo's `releases/latest`, found the drift below. Each tarball was downloaded and SHA256 computed fresh (no GitHub digest exists for source archives); version, URL, and SHA were updated and re-verified (0 mismatches). All are point/minor releases whose recipes reference the version only in the `url` line (build steps use the build system's srcdir handling — no hardcoded version paths).

- **base/** (13): `bc` 7.0.3→7.1.0, `boost` 1.90.0→1.91.0, `dracut` 110→111, `expat` 2.7.5→2.8.1, `gyp` 0.22.0→0.22.2, `hyprwayland-scanner` 0.4.5→0.4.6, `iana-etc` 20260409→20260511, `intel-ucode` 20260227→20260512, `libnghttp2` 1.68.1→1.69.0, `llvm` 22.1.3→22.1.6, `meson` 1.11.0→1.11.1, `mimalloc` 3.3.0→3.3.2, `protobuf` 34.1→35.0.
- **ai/** (12): `containerd` 2.2.3→2.3.1, `crun` 1.27→1.28, `cython` 3.2.4→3.2.5, `huggingface-hub-cli` 1.11.0→1.16.4, `jupyter-server` 2.17.0→2.18.2, `nccl` 2.30.3→2.30.4, `openblas` 0.3.32→0.3.33, `pycurl` 7.45.7→7.46.0, `python-numpy` 2.4.4→2.4.6, `python-pandas` 3.0.2→3.0.3, `slirp4netns` 1.3.3→1.3.4, `vulkan-compute-tools` 1.4.341→1.4.352.
- **desktops/** (20): `aquamarine` 0.10.0→0.11.0, `cups` 2.4.16→2.4.19, `elogind` 255.22→255.25, `glslang` 16.2.0→16.3.0, `harfbuzz` 14.1.0→14.2.0, `hunspell` 1.7.2→1.7.3, `hwdata` 0.406→0.407, `kitty` 0.46.2→0.47.0, `libblockdev` 3.4.0→3.5.0, `libde265` 1.0.18→1.1.0, `libheif` 1.21.2→1.22.2, `libusb` 1.0.29→1.0.30, `libxmlb` 0.3.26→0.3.27, `minizip` 4.1.0→4.2.1, `pipewire` 1.6.3→1.6.6, `sdbus-cpp` 2.2.1→2.3.1, `tree-sitter` 0.26.8→0.26.9, `vulkan-headers` 1.4.349→1.4.352, `vulkan-loader` 1.4.349→1.4.352, `yazi` 26.1.22→26.5.6.
- **edge/ + network/** (2): `dhcpcd` 10.3.1→10.3.2 (both recipes).
- **browser/** (1): `midori` 11.6.5.1→11.8 (npm build; latest *release* — the `v12` git tag is unpublished). Its `agnos-defaults.patch` should be re-validated against 11.8 at build time.

`base/llvm` (22.1.x patch), `base/boost` (minor), and `desktops/elogind` were the three larger/corrected items pulled forward from the deferred set after confirming their build steps reference no hardcoded version paths; each SHA was verified against the full source tarball (llvm ≈159 MB). `elogind` was corrected to **255.25** — its `releases/latest` (the 257.x git tags are not published releases); the prior recipe also pointed at a non-existent `V255.22` tag, now a canonical `archive/refs/tags/v255.25` URL. `base/protobuf` 34.1→35.0 was likewise cleared from the deferred set after confirming it is safe: its three dependents (`agnosai`, `ifran`, `containerd`) use protobuf only as a build-time `protoc` (backward-compatible codegen — containerd is Go and vendors its own runtime, no libprotobuf ABI linkage), and the pinned `abseil-cpp` 20260107.1 satisfies protobuf 35's minimum (`-Dprotobuf_ABSL_PROVIDER=package`).

### Third-party — AI/ML stack

Bumped to current `releases/latest`, SHAs verified against the full source tarballs (pytorch ≈410 MB, onnxruntime ≈271 MB downloaded + hashed). These move together coherently (vllm depends on pytorch + transformers): `ai/python-transformers` 5.5.4→5.9.0 and `ai/vllm` 0.19.0→0.21.0 (pure `pip install .`), `ai/ollama` 0.20.7→0.24.0 (`go build`), `ai/python-pytorch` 2.11.0→2.12.0 and `ai/onnxruntime` 1.24.4→1.26.0 (generic `cmake … -DCMAKE_BUILD_TYPE=Release` / `make` — build flags unchanged across the minor bump; CI/takumi validates the actual compile).

### Third-party — not bumped (with rationale)

**`browser/brave` was not bumped — release-channel mismatch.** Brave's GitHub tags interleave channels: the latest *stable* (`releases/latest`) is **v1.90.124** (Chromium 148), which is *older* than the recipe's current **1.91.64** (itself a beta-channel tag), while the drift-detected **v1.93.1** is a **Nightly**. Bumping to 1.93.1 would ship a nightly; moving to current stable would be a downgrade. Left unchanged pending a decision on which Brave channel AGNOS tracks — and it needs a real Chromium-scale build to validate either way.

Two deliberate non-bumps: **`base/openssl` + `edge/openssl` stay on 3.5.6** — that is the latest 3.5.x patch (no 3.5.7 exists) and the only newer release is the **4.0.0 major**, which is the wrong track for a base distro pinned to the OpenSSL LTS line; a 4.0 migration is its own project. **`base/sysvinit` stays on 3.14** — the 3.15 git tag has no published release asset (404), so 3.14 remains the latest *released* version.

### Third-party — filtered as false positives (no change)

The raw max-tag sweep flagged these, but each recipe is already on the latest stable; the "newer" hit was a pre-release, an unrelated subproject/legacy tag, or a different release line: `redis7` (`twitter-20100825`), `desktops/opus` (`draft-15`), `desktops/icu` (`brs/…` branch), `desktops/libva` (`staging-…`), `desktops/libjpeg-turbo` (`jpeg-10` API tag), `desktops/msgpack-c` (recipe tracks the `c-` line, not `cpp-`), `desktops/wxwidgets` (`BKFILE_…`), `network/libnl` (already 3.12.0), `base/c-ares` (`curl-7_19_4`), `base/ninja` (`release-120715`), `base/shadow` (`20001016`), `base/squashfs-tools` (`CVE-…`), `base/bun` (canary date tag), `ai/rocm` (`therock-…` build-system tag).

## [1.0.1] - 2026-04-28

A maintenance / drift-cleanup release. No new categories, no semantic changes to the recipe schema. Driven by a P(-1)-style audit pass: the Cyrius toolchain bumped from 5.2 → 5.7.x; AGNOS-native packages that ported from Rust → Cyrius upstream had their recipes updated to match; static sweeps for header drift, naming convention, hardening, broken release_asset globs, and stale cc2 references; root-level `ifran.cyml` moved into `ai/`. Validator clean across all 562+ recipes.

### Cyrius toolchain bump (2026-04-28)

- **`base/cyrius.cyml`** 5.2.0 → **5.7.25**. Tarball SHA256 verified (`5d964a2e...`) against the live `cyrius-5.7.25-x86_64-linux.tar.gz` release. Install now ships two new binaries that landed during the 5.3–5.7 cycle: `cyriusly` (workspace runner) and `cyrld` (linker driver). Hardening flags populated (`pie`, `fullrelro`, `fortify`, `stackprotector`, `bindnow`) — previous recipe carried an empty `hardening = []` even though the upstream build links these by default.
- **`marketplace/cyrius.cyml`** rewritten on top of the bump. Header was stuck on the pre-self-hosting era ("v0.1.0 / cc2 / asm / cyrb / Assembly up. No Rust."); now reflects the 5.7.x toolchain. Install copies the full set (`cc5`, `cyrius`, `cyrc`, `cyrfmt`, `cyrlint`, `cyrdoc`, `cyriusly`, `cyrld`, `ark`, helper scripts, asm seed, stdlib). `release_asset` glob fixed (`*-x86_64-linux.tar.gz`, the actual upstream pattern; was the never-matching `*-linux-amd64.tar.gz`). Dropped the `rust` group tag (Cyrius is fully self-hosted — no Rust dep at any layer). Hardening populated. SHA256 verified (`5d964a2e...`).

### Language updates — Rust → Cyrius ports

Three marketplace recipes had stale `build = ["rust"]` deps and `groups = [..., "rust"]` tags from before the upstream Cyrius ports landed. Build commands updated to `cyrius build` / `cyrius test`, deps swapped to `cyrius`, group tag swapped to `cyrius`. Headers fixed (each was citing the last Rust version even though `version` had been bumped past the port).

- **`marketplace/kybernet.cyml`** 1.0.1 → **1.0.2**. Header `Lib: kybernet = "0.51.0" in Cargo.toml` replaced with the actual current language line. `release_asset` glob fixed to `*-src.tar.gz`. SHA256 verified (`8a9dc9a3...`). Build switched from `cargo build --release` / `cargo test --workspace` to `cyrius build` / `cyrius test src/test.cyr`.
- **`marketplace/daimon.cyml`** 1.1.1 → **1.1.4**. Upstream README documents the port: 9,724 LOC Rust → 4,141 LOC Cyrius, 181 KB binary. Recipe header reflects this. `release_asset` glob fixed to `*-src.tar.gz` (was the never-matching `*-linux-amd64.tar.gz`). Dropped `openssl` from runtime+build deps — Cyrius `sandhi` stdlib module handles TLS, no openssl link. SHA256 verified (`132d83a2...`).
- **`marketplace/vidya.cyml`** 2.1.0 → **2.3.0**. Header `Lib: vidya = "1.0.0" in Cargo.toml` replaced. Upstream `cyrius.cyml` builds `src/main.cyr` → `build/vidya`; recipe now installs that bin plus the read-only content corpus to `/usr/share/vidya/content`. `runtime` switched from `rust-crate` to `native-binary`. Two Landlock blocks added (`/usr/share/vidya` ro, `/tmp` rw) matching daimon's modern sandbox shape. `release_asset` glob fixed to `*-src.tar.gz` (was `"source"`). SHA256 verified (`3359cd66...`).

### base/kybernet build flow

- **`base/kybernet.cyml`** 1.0.1 → **1.0.2**. Build switched from the direct-pipe `cat src/main.cyr | cc5 > build/kybernet` to `cyrius build`. The 1.0.x source tree carries `cyrius.cyml` + `cyrius.lock` with stdlib/agnosys/sakshi/sigil deps that the bare `cc5` pipe cannot resolve; the modern build tool is required. SHA256 verified (`8a9dc9a3...`).

### Added — base OS items (cat / vi-vim counterparts)

Two AGNOS-native CLI tools promoted from "nice to have" to first-class base recipes, sitting alongside `coreutils`/`less` rather than in marketplace. Both ship as prebuilt x86_64 tarballs (same pattern as `base/cyrius`) so they have no build deps and are installable any time after glibc is up.

- **`base/owl.cyml`** — owl 1.1.9. `cat` replacement: pipe-friendly, line numbers, syntax highlighting (eleven starter grammars), git-aware decorations, hex/binary mode, auto-paging. Decorations switch off automatically when stdout is not a TTY. Installed bin to `/usr/bin/owl`, grammars to `/usr/share/owl/grammars/`. SHA256 verified (`b21a9f21...`).
- **`base/cyim.cyml`** — cyim 1.2.1. `vi`/`vim` replacement: modal editor in the vi → vim → nvim → cyim lineage, written in Cyrius — no Lua, no Vimscript, no plugin sandbox. Drives both interactive (`cyim <file>`) and non-interactive scripted edits (`--write`, `--replace`, `--replace-all`, `--batch`, `--grep`, `--expect`/`--expect-N`). Installed bin to `/usr/bin/cyim`, grammars to `/usr/share/cyim/grammars/`. SHA256 verified (`40f75f09...`).

Note: not added to `build-order.txt` — base/cyrius and base/kybernet aren't in build-order either; that file currently covers only the LFS bootstrap chain. Adding the Cyrius-language toolchain + downstream tools (cyrius, kybernet, owl, cyim) into a new tier 1f is tracked separately in roadmap.

### Removed

- **`marketplace/cyrius-seed.cyml`** — upstream `MacCracken/cyrius-seed` repo returns 404 (deleted upstream). The seed/asm bootstrap flow is now subsumed by the `asm` binary inside the cyrius release tarball (installed by `base/cyrius.cyml` to `/usr/lib/cyrius/asm`). References in `CHANGELOG.md` and `docs/development/roadmap.md` placeholder lists trimmed.

### Recipe sweep — Tier A (drift fixes, 2026-04-28)

Static audit pass across all 562 recipes. Findings categorised; mechanical, zero-risk fixes applied.

- **Header/version drift — 32 recipes.** Header comments cited a stale `vX.Y.Z` from before the last bump. Patched only the tightly-scoped idioms (`Status: Released — vX.Y.Z`, `Lib: name = "X.Y.Z" in Cargo.toml`, `Pre-release vX.Y.Z`, `Hardened — vX.Y.Z`) so prose mentions of unrelated semvers (e.g. `802.15.4` in `edge/esp32-agent.cyml`, `MQTT 3.1.1`, `0.8.5` referencing the old redhat libcap-ng mirror) were left alone. First pass over-matched and was reverted; second pass uses anchored patterns. Files: aethersafta, agnos-kernel, agnoshi, agnostik, agnosys, ai-hwaccel, argonaut, ark, avatara, bote, dhvani, hisab, hoosh, ifran, itihas, kiran, majra, nein, nous, phylax, ranga, sankhya, shabda, shabdakosh, sharira, shravan, sigil, svara, szal, t-ron, tarang, yukti.
- **`marketplace/agnos-kernel.cyml` — cc2 → cc5.** Install step `cat kernel/agnos.cyr | cc2 > build/agnos` retired the cc2 binary that was removed during the 5.x toolchain transition. Swapped to cc5 to match `base/cyrius`. Note: this recipe still has additional drift (version 1.22.0 vs upstream 1.26.1; `release_asset = "agnos-*-x86_64.tar.gz"` glob never matched — actual asset is `agnos-1.26.1-src.tar.gz` + bare `agnos-x86_64`); deferred to Tier B alongside the cargo→cyrius port sweep.

### Recipe sweep — Tier C (housekeeping, 2026-04-28)

- **`pip` stripped from build deps — 14 recipes.** Per CLAUDE.md naming conventions: `pip` ships with `python`; recipes should depend on `python` and invoke `python -m pip` in build scripts. Cleaned: `base/gyp.cyml`, `marketplace/agnostic.cyml`, and 12 `ai/*` recipes (cython, huggingface-hub-cli, jupyter-server, pycups, pycurl, python-numpy, python-pandas, python-pytorch, python-safetensors, python-scipy, python-transformers, vllm). The `base/pip.cyml` meta-package is preserved (allows bazaar recipes that list `pip` as a dep to resolve).
- **`pkg-config` → `pkgconf` in build deps — 14 recipes.** Canonical AGNOS dep name is `pkgconf` (which already installs `/usr/bin/pkg-config` as a compat symlink). Cleaned: 7 browser recipes (brave, chromium, falkon, firefox, librewolf, midori, zen), both database recipes (postgresql17, redis7), all four python recipes (3.12, 3.13, 3.13t, 3.14), and `ifran.cyml`. The `base/pkg-config.cyml` meta-package is preserved.
- **`npm` stripped from `browser/midori.cyml`.** Deps already listed `nodejs`; per convention `npm` ships with it.
- **Hardening flags filled — 2 base recipes.** `base/firecracker.cyml` and `base/gvisor.cyml` ship binaries but had `hardening = []`. Populated with the standard set (`pie`, `fullrelro`, `fortify`, `stackprotector`, `bindnow`). `base/agnos-kernel.cyml` was left as `hardening = []` — userspace hardening flags don't apply to a bare-metal kernel binary.

### Tier B — Rust→Cyrius port discovery (2026-04-28)

Probed 98 marketplace MacCracken/* recipes against upstream HEAD trees (`cyrius.cyml` / `cyrius.toml` / `Cargo.toml` presence). Classification, used to scope the port pass:

- **26 confirmed ported to Cyrius** — upstream has a Cyrius manifest at root, no `Cargo.toml`. 16 use the older `cyrius.cyml` naming, 10 use the newer `cyrius.toml`.
- **64 confirmed still Rust** — `Cargo.toml` only. Existing `cargo build` recipes are correct, no action.
- **8 ambiguous** — split into roadmapped placeholders (`abacus`, `mela`, `murti`, `samay`, `seema`, `tanur` — intentionally unscaffolded, not deletion candidates) and container-shaped repos (`bullshift`, `photisnadi`) that have neither `Cargo.toml` nor a Cyrius manifest at root, only a `Dockerfile`. The container set needs a separate "container-recipe shape" decision before any rewrite.

### Tier B — set 1 ports (16 cyrius.cyml recipes, 2026-04-28)

Recipes ported from `cargo build` / `build = ["rust"]` / `groups = [..., "rust"]` to the daimon/kybernet/vidya template: `cyrius build` / `build = ["cyrius"]` / `groups = [..., "cyrius"]`. `release_asset` globs corrected to actual upstream patterns. SHA256 verified against API-reported digests for every recipe (and against fresh tarball download for the 5 bare-binary ports). Marketplace metadata, sandbox config, and Landlock blocks preserved verbatim from prior recipe.

**Bare-binary installs (upstream ships a single `<name>` file):**
- `marketplace/agnova.cyml` 0.1.0 (rebuild — same version, now Cyrius). SHA `6fdbbf3a…`.
- `marketplace/ark.cyml` 0.8.0. SHA `863ff4b3…`.
- `marketplace/hisab.cyml` 2.2.0. SHA `9e9c598c…`.
- `marketplace/phylax.cyml` 1.0.0. SHA `de88bc11…`.
- `marketplace/shakti.cyml` 0.2.2. SHA `a062ad62…`.

**Source-tarball builds (`<name>-<version>-src.tar.gz`, build with `cyrius build`):**
- `marketplace/abaco.cyml` 2.1.0 → **2.2.0**. SHA `5a153ec1…`.
- `marketplace/agnostik.cyml` 0.96.0 → **1.0.0**. SHA `5c6b04ac…`. Library — install ships source tree to `/usr/lib/agnostik/` for inspection (real consumers use `[deps.agnostik]` git deps).
- `marketplace/agnosys.cyml` 0.97.2 → **1.0.2**. SHA `71ebd125…`. Library — same install pattern.
- `marketplace/argonaut.cyml` 1.2.0 → **1.5.0**. SHA `96447ebe…`. Used by kybernet for service management.
- `marketplace/libro.cyml` 0.92.0 → **2.0.5**. SHA `0f2226d5…`. Upstream output is `./libro` (not `build/libro`).
- `marketplace/mabda.cyml` 1.0.0 → **2.5.0**. SHA `bd4d05bf…`. Pure library — `cyrius build` only produces a smoke test (`build/mabda_smoke`); recipe ships source tree, not a binary.
- `marketplace/majra.cyml` 2.2.0 → **2.4.1**. SHA `9732fb92…`.
- `marketplace/yukti.cyml` 1.2.0 → **2.1.1**. SHA `a783b379…`.

**Plain tarball (no `-src` suffix):**
- `marketplace/sigil.cyml` 2.4.2 → **2.9.4**. SHA `b4d8d639…`. Upstream tarball is `sigil-2.9.4.tar.gz`.

**Binary tarball:**
- `marketplace/nous.cyml` 1.1.1 (rebuild — same version, now Cyrius). SHA `d7c2ab64…`. Upstream ships a prebuilt `nous-1.1.1-x86_64-linux.tar.gz`.

**Scaffold-state (no published release):**
- `marketplace/takumi.cyml` — kept at 0.1.0 with `# TODO` SHA. Upstream has a default-branch `cyrius.cyml` at 0.8.0 but no published release yet. Switched groups + build deps to Cyrius preemptively; release_asset glob set to anticipated `takumi-*-src.tar.gz` pattern.

### Tier B — what's left

### Root /ifran.cyml moved to ai/ (2026-04-28)

The system-package recipe for ifran was sitting at the repo root — illegal layout per the category-subdirectory convention; predated this audit cycle. Moved via `git mv ifran.cyml ai/ifran.cyml` (history preserved). The marketplace bundle variant `marketplace/ifran.cyml` is unchanged. Ifran upstream is still Rust (`Cargo.toml` at HEAD, no Cyrius manifest), so the recipe stays on `cargo build` for now — port lands when upstream cuts a Cyrius release.

### base/bazaar — Cyrius port (2026-04-28)

- **`base/bazaar.cyml`** 2026.3.18 → **1.0.0** (upstream's first stable release, versioned in lockstep with zugot tags). SHA `85e7c5d5…` verified against `bazaar-1.0.0-src.tar.gz`. Source switched from `local = true` to the upstream release tarball. Build switched from `cargo build --release --bin bazaar` to `cyrius build`. Output binary renamed from `bazaar` to `bazaar-validate` (matches upstream `cyrius.cyml` `output = "build/bazaar-validate"`); the now-meaningless `ark-bazaar` symlink dropped (user-facing commands ride on `ark bazaar <subcommand>` rather than a standalone binary). Default `/etc/agnos/bazaar/config.toml` heredoc preserved verbatim.

### agnos-kernel bump (2026-04-28)

- **`base/agnos-kernel.cyml`** 1.22.0 → **1.26.1**. SHA `c2b82039…` verified against `agnos-1.26.1-src.tar.gz`. Build switched from the bare `cat kernel/agnos.cyr | cc5 > build/agnos` pipe to `cyrius build` (upstream `cyrius.cyml` declares `entry = "kernel/agnos.cyr"`, `output = "build/agnos"`; no external deps so `cyrius deps` is a no-op). Comment added explaining `hardening = []` is intentional for a freestanding multiboot1 ELF.
- **`marketplace/agnos-kernel.cyml`** 1.22.0 → **1.26.1**. SHA `c2b82039…`. `release_asset` glob `agnos-*-x86_64.tar.gz` (never matched — upstream ships `*-src.tar.gz` + bare `agnos-x86_64`) corrected to `agnos-*-src.tar.gz`. Build step swapped from `cat | cc5` to `cyrius build`. Same `hardening = []` annotation.

### Tier A follow-up — Status header drift (2026-04-28)

The first Tier A pass (anchored on `Status: Released — vX.Y.Z[.]$`) missed Status lines that have prose appended after the version (`v0.29.4 on crates.io + GitHub.`, `v0.29.4 (linux amd64 + arm64).`, etc.). Caught in a second sweep:

- `marketplace/ranga.cyml`: `Status: Published — v0.29.4 on crates.io + GitHub` → `v1.0.0`
- `marketplace/selah.cyml`: `Status: Published — v0.29.4 (linux amd64 + arm64)` → `v2026.3.17`
- `marketplace/tarang.cyml`: `Status: Published — v0.21.3 on crates.io + GitHub` → `v2026.3.18`
- `marketplace/tazama.cyml`: prose cross-ref `tarang 0.20.3` → `tarang 2026.3.18` (tarang's bumped version, not tazama's own)

### Tier B — set 2 ports (10 cyrius.toml recipes, 2026-04-28)

Same daimon/kybernet/vidya template applied. Set 2 upstreams overwhelmingly publish a single bare-binary asset (`<name>` with no version/platform suffix), so 9 of 10 are bare-bin installs. Marketplace metadata, sandbox config, and Landlock blocks preserved verbatim from prior recipe; SHA256 verified against API digest and spot-checked against fresh downloads.

**Bare-binary installs:**
- `marketplace/agnoshi.cyml` 1.0.0 (rebuild — same version, now Cyrius). SHA `af7aae40…`. Bin renamed `agnsh` → `agnoshi` to match upstream asset name.
- `marketplace/ai-hwaccel.cyml` 2.0.0 (rebuild). SHA `121e90dd…`.
- `marketplace/avatara.cyml` 2.3.0 (rebuild). SHA `f2b2e085…`.
- `marketplace/bote.cyml` 2.5.1 (rebuild). SHA `2aa7359d…`.
- `marketplace/hoosh.cyml` 2.0.0 (rebuild). SHA `ba417a91…`. Dropped `openssl` runtime dep — upstream `cyrius.toml` confirms TLS via `sandhi` stdlib, no openssl link.
- `marketplace/itihas.cyml` 2.2.0 (rebuild). SHA `1501480a…`.
- `marketplace/kavach.cyml` 2.0.0 → **3.0.0**. SHA `7876b104…`.
- `marketplace/nein.cyml` 1.0.0 (rebuild). SHA `68b5d020…`.
- `marketplace/t-ron.cyml` 2.0.0 (rebuild). SHA `69e28fe9…`.

**Source-tarball build:**
- `marketplace/shravan.cyml` 2.3.2 (rebuild). SHA `c9e4d6ce…`. `cyrius build` → `build/shravan`.

This closes the rust→cyrius port pass for the 26 confirmed-ported recipes (16 cyml in set 1 + 10 toml in set 2).
- **Container-shaped (2)** — `bullshift`, `photisnadi`. Need a recipe-shape decision (do we install upstream's container, or run a build with the upstream Dockerfile, or something else?).
- **Roadmapped placeholders (6)** — `abacus`, `mela`, `murti`, `samay`, `seema`, `tanur`. Per the user, intentionally unscaffolded — leave the recipes as-is.

### Notes

- Cyrius 5.7.26 was tagged but swallowed by an in-flight 5.7.27; this bump targets 5.7.25 (latest published at audit time, 2026-04-28T19:12Z). Re-bump once 5.7.27 lands.

## [1.0.0] - 2026-04-17

First stable release. Zugot grew from ~426 recipes to **561** across a single
hardening + expansion pass; introduced the validator + CI; formalized naming
conventions; delivered a dated CVE audit; renamed the `desktop/` directory to
`desktops/` reflecting that Wayland won't be the only desktop AGNOS ships.

See `docs/adr/` for the architectural decisions that shaped this release.

### Security (audit 2026-04-17)

See `docs/audit/2026-04-17.md` for the full report.

- **`base/gnupg.cyml`** 2.4.9 → **2.5.18** (CVE-2026-24881, CVSS 9.8 CRITICAL — stack-based buffer overflow in gpg-agent CMS `PKDECRYPT` path, crafted S/MIME `EnvelopedData` → RCE/DoS). The 2.4.x stable branch is EOL 2026-06-30 and upstream did not backport; migration to 2.5.x was the only path. SHA256 verified from fresh download (`0dbd64e0...`).

### Security — monitor (no upstream fix yet)

Seven packages at the latest upstream but with known unpatched CVEs. Documented in `docs/development/roadmap.md` §P2 and `docs/audit/2026-04-17.md`:

- `base/sudo.cyml` 1.9.17p2 — CVE-2026-35535 (CVSS 7.4, local privesc)
- `base/glibc.cyml` 2.43 — CVE-2026-4046 (CVSS 7.5, iconv DoS)
- `desktops/libtiff.cyml` 4.7.1 — CVE-2025-61144/61143
- `base/binutils.cyml` 2.46.0 — CVE-2026-4647 + older (RHSA backports available)
- `desktops/gstreamer.cyml` + plugins 1.28.2 — CVE-2026-5056 (CVSS 7.8 local)
- `base/libarchive.cyml` 3.8.7 — CVE-2026-4111 (RAR5 DoS)
- `desktops/libxslt.cyml` 1.1.45 — CVE-2025-11731 + 3 older (project under-maintained)

Plus `base/nss.cyml` 3.122.1 — CVE-2026-2781/4727 status unclear until Mozilla release notes publish.

### Documentation

- New `docs/audit/2026-04-17.md` — first external-research CVE audit. Structure is reusable: one file per audit pass, dated. Next cycle ~2026-05-15.
- New `VERSION` file (`1.0.0`).
- New `docs/adr/` — Architecture Decision Records for the major design calls (CYML format, `desktops` pluralization, naming conventions, validator+CI, dated audit cadence).

### Straggler SHA Population (2026-04-17)

- **`base/gn.cyml`** — pinned to commit `ab5eb178` (main-branch head 2026-04-17); version field `20260417-ab5eb178`. SHA256 verified (`5fbe3e56...`). googlesource archive endpoint requires `Accept: application/x-gzip` header; documented in recipe comment.
- **`browser/chromium.cyml`** — SHA256 populated (`8430437c...`). 5.3GB tarball fetched + hashed in one pass (~3.5 min on this host); the prior "too large" note overstated the difficulty. No bug, but now reproducible by default.

### Directory rename (2026-04-17) — `desktop/` → `desktops/`

Completing the plural-pluralisation initiated in the groups-field rename:
- Moved 176 recipe files via `git mv desktop/ desktops/` (history preserved)
- `build-order.txt` path entries updated (70 `desktop/X` → `desktops/X`)
- `README.md` tree diagram + category table
- `CLAUDE.md` tree diagram
- `docs/development/roadmap.md` all recipe path references

Downstream consumers that hardcode the recipe directory path must update to `desktops/`.

### Validator Closure (2026-04-17) — 151 → 0 unresolved

Full sweep of issues surfaced by `scripts/validate_recipes.py`. Validator now reports **`OK: all recipes validate clean`**.

#### Mass renames (convention fixes)
- `python3` → `python` across 21 recipes
- `libpipewire` → `pipewire` across 9 recipes
- All `-dev` suffixes stripped from deps (openssl-dev, zlib-dev, pam-dev, sqlite-dev, wayland-dev, postgresql-dev, etc.)
- `pam` → `linux-pam`; `freetype2` → `freetype`; `postgresql`/`postgresql-dev` → `postgresql17`; `systemd-libs` → `elogind`

#### New recipes — 30 added

Build tools: `brotli` 1.2.0, `c-ares` 1.34.6, `docbook-xsl` 1.79.2, `gyp` 0.22.0, `gn` 20260410, `autoconf2.13`, `squashfs-tools` 4.7.5, `bun` 1.3.12, `ruby` 3.4.9

Libraries: `libpsl` 0.21.5, `libyaml` 0.2.5, `mimalloc` 3.3.0, `parted` 1.9.0, `cbindgen` 0.29.2, `at-spi2-core` 2.60.0, `dbus-glib` 0.100.2, `libgtop` 2.41.3, `libsoup` 3.6.6, `libxmlb` 0.3.26, `libxdamage` 1.1.7, `libxcomposite` 0.4.7, `webkit2gtk-4.1` 2.52.3, `extra-cmake-modules` 6.25.0

Meta-package aliases (depend on canonical package, zero build): `clang` → llvm, `lld` → llvm, `gfortran` → gcc, `libuuid` → util-linux, `libltdl` → libtool, `libgbm` → mesa, `libseat` → seatd, `pipewire-jack` → pipewire

#### Filename/package-name mismatches fixed

Renames via `git mv`:
- `python/cpython-3.12.cyml` → `python3.12.cyml` (+ 3.13, 3.13-freethreaded→3.13t, 3.14)
- `database/pgvector-0.8.cyml` → `pgvector.cyml`
- `database/postgresql-17.cyml` → `postgresql17.cyml`
- `database/redis-7.cyml` → `redis7.cyml`
- `edge/kernel.cyml` → `kernel-edge.cyml`

Package-name edits (filename kept):
- `desktop/libsigcpp.cyml` — package renamed `libsigc++` → `libsigcpp`
- `browser/zen.cyml` — package renamed `zen-browser` → `zen`

### P3 Roadmap — Tooling (2026-04-17)

- **`scripts/validate_recipes.py`** — new. Parses every `*.cyml` via stdlib `tomllib` and reports:
  1. TOML/CYML parse errors (also catches the class of lax-parser-accepts-but-strict-parser-fails issues like `\.` inside `"""..."""`)
  2. Filename ≠ `[package].name` mismatches
  3. Empty `sha256` without a `# TODO` comment
  4. Unresolved `[depends].runtime` / `[depends].build` entries

  Supports `--check-against <path>` for cross-checking bazaar against zugot. First run against the current tree surfaced 151 legitimate issues (mostly `python3→python` renames never applied to `ai/*.cyml`; a handful of missing recipes: gfortran, docbook-xsl, brotli, c-ares, gyp) — enumerated in roadmap under "Follow-ups surfaced by the validator".

- **`.github/workflows/validate-recipes.yml`** — new. Runs the validator on every push to `main` and every PR.

### P2 Roadmap — Upstream Transitions (2026-04-17)

Four recipes needed coordinated updates for upstream changes:

- **`base/libcap-ng.cyml`** 0.8.5 → **0.9.3**. Switched source from `people.redhat.com` (stuck at 0.8.5) to GitHub archive (`stevegrubb/libcap-ng`). Added `autogen.sh` in pre_build and `autoconf`/`automake`/`libtool` to build deps since GitHub tarballs ship without pre-generated `configure`. SHA256 verified (`fe11ebbb...`).
- **`desktop/nvidia-driver.cyml`** 570.133.07 → **595.58.03** (production stable channel). SHA256 verified from download.nvidia.com (423MB .run installer).
- **`desktop/zathura.cyml`** 0.5.14 → **2026.03.27**. Upstream switched from semver to date-based versioning; URL and version updated. SHA256 verified.
- **`desktop/girara.cyml`** 0.4.5 → **2026.02.04**. Same date-based versioning transition. SHA256 verified.

### P1 Roadmap Items Resolved (2026-04-17)

First pass through the P1 items in `docs/development/roadmap.md`:

#### `base/cyrius.cyml` — rewritten (0.9.0 → 5.2.0)
Switched from the stale `release_asset = "cc2"` pattern to a direct `url` pointing at the pre-built `cyrius-5.2.0-x86_64-linux.tar.gz` release tarball. Install now copies the full 5.x toolchain (`cc5`, `cyrius`, `cyrc`, `cyrfmt`, `cyrlint`, `cyrdoc`, `ark`, helper scripts, stdlib) from the tarball. SHA256 populated (`537da95c...`). Downstream build references to `cc2` updated to `cc5` in `kybernet` and `agnos-kernel`.

#### `base/kybernet.cyml` (0.9.0 → 1.0.1)
Switched from `release_asset = "kybernet-x86_64"` (pre-built binary) to building from `kybernet-1.0.1-src.tar.gz` via `cc5`. SHA256 populated (`f9c88e97...`).

#### `base/agnos-kernel.cyml` (1.0.0 → 1.22.0)
Clarified naming in header comment (upstream repo is `MacCracken/agnos`, recipe name `agnos-kernel` describes the kernel component). Switched to building from `agnos-1.22.0-src.tar.gz` via `cc5`. SHA256 populated (`177bf9e8...`).

#### `base/gvisor.cyml` — pinned (`latest` → `20260413.0`)
Replaced the rolling `/release/latest/` URL (SHA would silently drift) with pinned `/release/20260413/x86_64/runsc`. SHA256 updated to match pinned build (`c97966a7...`).

#### SHA population backlog
- `base/boost.cyml` — SHA256 populated (`9e6bee9a...`; tarball verified at 51MB)
- `desktop/luajit.cyml` — pinned to commit `18b087cd` (v2.1 branch snapshot), version field `2.1-18b087cd`, SHA256 populated (`88a592af...`)
- `browser/chromium.cyml` — still TODO (6GB tarball); noted in roadmap for dev-machine fetch before release build

### Version Bumps — Marketplace (39 AGNOS-native packages)

Marketplace audit against upstream `MacCracken/*` GitHub tags (`git ls-remote` after API rate-limit). All SHA256 values remain TODO per existing convention for unreleased `release_asset` bundles — SHAs get populated when consumers build against the actual release tarball.

#### Tier 1 (>1.0 major version bumps)
- abaco: 1.1.0 → 2.1.0
- ai-hwaccel: 1.0.0 → 2.0.0
- hoosh: 1.2.0 → 2.0.0
- itihas: 1.0.1 → 2.2.0
- hisab: 1.4.0 → 2.2.0
- majra: 1.0.4 → 2.2.0
- sankhya: 1.0.0 → 2.0.0
- shabda: 1.1.0 → 2.0.0
- shabdakosh: 1.1.0 → 2.0.0
- svara: 1.1.1 → 2.0.0
- t-ron: 0.90.0 → 2.0.0
- vidya: 1.0.0 → 2.1.0

#### Tier 2 (sub-1.0 → 1.x, big jumps)
- agnos-kernel: 1.0.0 → 1.22.0
- agnoshi: 0.90.0 → 1.0.0
- agnostik: 0.90.0 → 0.96.0
- agnosys: 0.51.0 → 0.97.2
- argonaut: 0.90.0 → 1.2.0
- ark: 0.1.0 → 0.8.0
- aethersafta: 0.25.3 → 0.50.0
- avatara: 1.0.1 → 2.3.0
- bote: 0.92.0 → 2.5.1
- cyrius: 0.1.0 → 5.2.0 (recipe massively stale; upstream now at 5.x)
- daimon: 0.6.0 → 1.1.1
- kiran: 0.26.3 → 1.0.0
- kybernet: 0.51.0 → 1.0.1
- nein: 0.90.0 → 1.0.0
- nous: 0.1.0 → 1.1.1
- phylax: 0.5.0 → 1.0.0
- ranga: 0.29.4 → 1.0.0
- selah: 0.29.4 → 2026.3.17
- sigil: 1.0.0 → 2.4.2
- szal: 1.0.1 → 1.1.0
- sharira: 1.0.0 → 1.1.0
- shravan: 1.0.1 → 2.3.2
- tarang: 0.21.3 → 2026.3.18
- yukti: 0.25.3 → 1.2.0

#### Tier 3 (point-release bumps)
- dhvani: 1.0.0 → 1.1.0
- ifran: 1.2.0 → 1.3.0
- rasa: 2026.3.18 → 2026.3.23

### Flagged — Recipe AHEAD of upstream (no action)
These have recipe versions newer than current upstream tags — likely pre-release staging:
- secureyeoman, secureyeoman-agent, secureyeoman-lite, secureyeoman-primary, secureyeoman-sqlite: recipe 2026.3.28 vs upstream 2026.3.19
- stiva: recipe 2.0.0 vs upstream 1.0.0

### Flagged — No upstream tags yet (no action)
22 recipes where `git ls-remote` returns no tags — repos may exist but haven't had a release cut. Left at current recipe versions:
abacus, aegis, aethersafha, agnova, jantu, jivanu, kavach, libro, mabda, mastishk, mela, mneme, muharrir, murti, nazar, salai, samay, seema, shakti, takumi, tanur

### Fixed (bazaar-finds pass 2)

Four recipes had unescaped backslashes in `"""..."""` basic strings. TOML only accepts `\b \t \n \r \" \\ \uXXXX \UXXXXXXXX` as escapes — sequences like `\.` and `\;` are parse errors. Cyrius's current CYML parser is lax enough to accept them, but strict TOML-compatible consumers (Python `tomllib`, Rust `toml` crate) fail. Converted the offending blocks to literal multi-line strings (`'''...'''`) which don't process escapes:
- `base/shadow.cyml` (pre_build block with `sed 's/...\.N ...'` patterns)
- `base/nss.cyml` (install block with `find ... -exec ... \;`)
- `desktop/noto-fonts.cyml` (install block, same `\;` pattern)
- `edge/kernel.cyml` (install block, same `\;` pattern)

### Added (meta-packages — bazaar-finds pass 2 closure)

Three thin alias recipes so bazaar deps `pkg-config`, `pip`, `npm` resolve without requiring bazaar contributors to learn zugot's canonical naming:
- `base/pkg-config.cyml` — alias for `pkgconf` (real implementation already creates /usr/bin/pkg-config symlink)
- `base/pip.cyml` (name `pip`) — alias for python's bundled pip; installs `/usr/bin/pip → pip3`
- `base/npm.cyml` (name `npm`) — alias for nodejs's bundled npm

Initial filenames were `python-pip.cyml`/`nodejs-npm.cyml` (flagged in pass 3 for filename/package-name mismatch) and renamed here to match the `[package].name` convention used by the rest of zugot.

### Added (pass 3 closure)

- `ai/pycups.cyml` 2.0.4 — Python CUPS bindings (was `NOT added` in pass 2 per CLAUDE.md rule 9; pass-3 rationale revisited — these are small C extensions with clean deps on `python + cups`, so ship them as first-party recipes instead of pushing bazaar to do `pip install` in build scripts)
- `ai/pycurl.cyml` 7.45.7 — Python libcurl bindings (same reasoning)

This closes bazaar's unresolved count to **0**.

### Added

#### Base (new build tools — addresses bazaar cross-ref audit)
- nasm 2.16.03 (x86 assembler — unblocks firefox, librewolf, zen in browser/ and ffmpeg downstream)
- intltool 0.51.0 (i18n for GNOME/XFCE — unblocks avahi in edge/ and 6 bazaar recipes)
- itstool 2.0.7 (XML translation — unblocks 4 bazaar recipes)
- desktop-file-utils 0.28 (unblocks 4 bazaar recipes)
- vala 0.56.19 (unblocks 3 bazaar recipes)

#### Desktop (new Qt 6 stack — unblocks falkon + bazaar Qt consumers)
- qt6-base 6.10.3 (core modules)
- qt6-declarative 6.10.3 (QML/Quick)
- qt6-wayland 6.10.3 (Wayland integration)
- qt6-tools 6.10.3 (Linguist/Designer)
- qt6-webengine 6.10.3 (Chromium-based web engine for falkon)
- All Qt SHA256 values taken from Qt's `.tar.xz.sha256` sidecar files published alongside each tarball.

#### Base (remaining priority 1 build tools — bazaar audit)
- swig 4.4.1, xmlto 0.0.29, mm-common 1.0.7, gnome-doc-utils 0.20.10 (EOL upstream), hyprwayland-scanner 0.4.5

#### Base (zugot-internal gap closers — runtimes/tools)
- git 2.53.0 (used by base/bazaar, marketplace/delta, + 4 bazaar recipes)
- nodejs 24.15.0 (LTS; bundles npm — used by brave, chromium, midori, open-webui)
- nspr 4.38.2 (dep of nss)
- nss 3.122.1 (used by firefox, chromium, brave, thunderbird)
- protobuf 34.1 (dep of ifran, onnxruntime)
- fuse 3.18.2 (libfuse 3 — dep of lmstudio, container runtimes)
- abseil-cpp 20260107.1 (dep of protobuf)
- yasm 1.3.0 (dep of libvpx; nasm preferred elsewhere)
- boost 1.90.0 (recipe scaffolded with SHA256 TODO — 110MB tarball not auto-downloaded)
- unzip 6.0, zip 3.0 (Info-ZIP — libreoffice build deps)
- tree 2.3.2 (pass dep)

#### Desktop (GTK/GNOME ecosystem — 15 recipes)
- libhandy 1.8.3, libsecret 0.21.7, libnma 1.10.6, libpwquality 1.4.5, libportal 0.9.1
- gtk-layer-shell 0.10.1, adwaita-icon-theme 50.0, appstream 1.1.2, iso-codes 4.20.1
- libsigc++ 3.6.0, glibmm 2.88.0, cairomm 1.19.0, pangomm 2.56.1, atkmm 2.36.3, gtkmm3 3.24.10

#### Desktop (transitive deps for new recipes)
- xcb-util 0.4.1, hicolor-icon-theme 0.18, cracklib 2.10.3, speexdsp 1.2.1, pugixml 1.15

#### Desktop (XFCE stack — 7 recipes)
- exo 4.20.0, xfconf 4.20.0, libxfce4util 4.20.1, libxfce4ui 4.20.2
- libice 1.1.2, libsm 1.2.6, startup-notification 0.12 (upstream frozen)

#### Desktop (Hyprland support — 6 recipes)
- tomlplusplus 3.4.0, sdbus-cpp 2.2.1, xcb-util-wm 0.4.2, aquamarine 0.10.0, hyprcursor 0.1.13, libzip 1.11.4

#### Desktop (audio/video/codecs — 10 recipes)
- x264 (stable snapshot — note: rolling tarball, re-verify SHA on each build)
- libvpx 1.16.0, opus 1.5.2, lame 3.100, libwebp 1.6.0, giflib 6.1.3
- mbedtls 4.1.0, jansson 2.15.0, wxwidgets 3.3.2, portaudio 19.7.0
- pulseaudio 17.0 (legacy — PipeWire preferred; kept for browser/brave/chromium/firefox compat)

#### Desktop (C/C++ system libraries — 18 recipes)
- seatd 0.9.2 (blocks sway/wlroots/hyprland), libevent 2.1.12, libsodium 1.0.22
- libxinerama 1.1.6, libxslt 1.1.45, hunspell 1.7.2, oniguruma 6.9.10, libuv 1.52.1
- tree-sitter 0.26.8, luajit (rolling v2.1 branch — SHA256 TODO), msgpack-c 6.1.0, unibilium 2.1.2
- fmt 12.1.0, spdlog 1.17.0, minizip 4.1.0, libxt 1.3.1, graphite2 1.3.14, hwdata 0.406, libdvdread 7.0.1

#### Desktop/app-specific libs (5 recipes)
- babl 0.1.126, gegl 0.4.70 (GIMP engine); gsl 2.8, gdl 3.40.0 (Inkscape deps)

#### AI/containers stack additions
- cython 3.2.4 (Python C extension compiler)
- containerd 2.2.3 (CRI runtime)
- runc 1.4.2 (OCI reference runtime — zugot's crun is a drop-in alternative)
- fuse-overlayfs 1.16 (rootless container OverlayFS)

#### Network (legacy compat)
- iptables 1.8.13 (kept alongside nftables for containers/VPN tools)

### Documentation
- CLAUDE.md: expanded "Naming Conventions" section. Added rules for `linux-pam` (not `pam`), `x264/x265` (not `libx264/libx265`), and PyPI-package-policy (don't create zugot recipes for pip-installable Python packages like `pycups`, `pycurl` — use `python -m pip` in app-level manifests). Cross-references `noted-issues-bazaar-finds.md`.

### Changed
- Recipe file format: `.toml` → `.cyml` (Cyrius Markup Language). All 426 recipe files renamed via `git mv`. Content unchanged — CYML parses TOML syntax for single-entry (no `---` delimiter) files. Downstream consumers (ark, nous, takumi, mela) must update readers to accept `.cyml`.
- Group name: `"desktop"` → `"desktops"` (plural) in 130 recipes' `groups = [...]` field. Wayland will not be the only desktop AGNOS ships long-term, so the namespace is pluralized. Applied only to `groups` field — `seccomp_mode = "desktop"`, `tags = [..., "desktop", ...]`, `boot_mode = ["desktop"]`, and descriptive text with "desktop" in it are preserved. Downstream consumers that filter by group tag must update to `"desktops"`.

### Version Bumps

#### Python
- python3.13: 3.13.12 → 3.13.13 (SHA256 verified from python.org tarball)
- python3.13t: 3.13.2 → 3.13.13 (freethreaded; was 10 patches behind; SHA256 verified)
- python3.14: 3.14.3 → 3.14.4 (SHA256 verified from python.org tarball)

#### Network
- dhcpcd: 10.3.0 → 10.3.1 (SHA256 verified from release tarball)

#### Base (security-critical)
- linux kernel: 6.6.132 → 6.6.134 (LTS point release, SHA256 verified; install paths updated)
- openssl: 3.5.5 → 3.5.6 (3.5.x LTS, SHA256 verified)

#### Base (interpreters/languages)
- python: 3.13.12 → 3.13.13 (SHA256 verified from python.org)
- rust: 1.94.1 → 1.95.0 (SHA256 verified from static.rust-lang.org stable channel)
- llvm: 22.1.2 → 22.1.3 (SHA256 verified from GitHub release)

#### Base (init/system tools)
- kbd: 2.8.0 → 2.9.0 (SHA256 verified)
- iwd: 3.5 → 3.12 (7 versions behind, SHA256 verified)

#### Base (common libraries)
- libcap: 2.77 → 2.78 (SHA256 verified)
- libxcrypt: 4.4.38 → 4.5.2 (SHA256 verified)
- libunistring: 1.3 → 1.4.2 (SHA256 verified)

#### Base (auth/security)
- linux-pam: 1.7.1 → 1.7.2 (SHA256 verified from GitHub release)

#### Base (small libraries)
- libnftnl: 1.2.8 → 1.3.1 (SHA256 verified from netfilter.org)
- libpng: 1.6.56 → 1.6.58 (SHA256 verified)
- gettext: 0.26 → 1.0 (major version bump — first 1.x release, SHA256 verified from ftp.gnu.org)

#### Base (shell/text tools)
- file: 5.46 → 5.47 (SHA256 verified)
- groff: 1.23.0 → 1.24.1 (SHA256 verified)
- man-pages: 6.15 → 6.17 (SHA256 verified)
- dropbear: 2025.88 → 2025.89 (SHA256 verified)
- elfutils: 0.194 → 0.195 (SHA256 verified)

#### Base (build tools — meson/ninja)
- meson: 1.10.2 → 1.11.0 (SHA256 verified)
- ninja: 1.13.1 → 1.13.2 (SHA256 verified)

#### Base (network/firewall)
- nftables: 1.1.1 → 1.1.6 (SHA256 verified; matches edge/nftables)

#### Base (kernel/firmware)
- amd-ucode: 20260309 → 20260410 (SHA256 verified from cdn.kernel.org)
- linux-firmware: 20260309 → 20260410 (SHA256 verified from cdn.kernel.org)
- linux-api-headers: 6.6.130 → 6.6.134 (matches linux kernel bump, SHA256 verified)
- dracut: 105 → 110 (dracut-ng, 5 releases behind, SHA256 verified)

#### Base (sandbox/runtime)
- firecracker: 1.15.0 → 1.15.1 (SHA256 verified)

#### Base (other)
- iana-etc: 20250807 → 20260409 (SHA256 verified)

#### Base (filesystem/storage)
- cryptsetup: 2.8.4 → 2.8.6 (2.8.x LTS, SHA256 verified)
- lvm2: 2.03.28 → 2.03.39 (11 patch releases behind, SHA256 verified)

#### Base (core utilities)
- coreutils: 9.7 → 9.10 (SHA256 verified)
- texinfo: 7.2 → 7.3 (SHA256 verified)
- which: 2.21 → 2.23 (SHA256 verified)

#### Base (build tools)
- m4: 1.4.20 → 1.4.21 (SHA256 verified)
- autoconf: 2.72 → 2.73 (SHA256 verified)

#### Base (compression/archive)
- libarchive: 3.8.6 → 3.8.7 (SHA256 verified from GitHub)

#### Base (crypto/trust stack)
- libgcrypt: 1.12.1 → 1.12.2 (SHA256 verified)
- libgpg-error: 1.51 → 1.59 (8 minor versions, SHA256 verified)
- libksba: 1.6.7 → 1.6.8 (SHA256 verified)
- libtasn1: 4.19.0 → 4.21.0 (SHA256 verified)
- nettle: 3.10.1 → 3.10.2 (3.10.x stable track, SHA256 verified)
- p11-kit: 0.25.5 → 0.26.2 (SHA256 verified)

#### Desktop (batch 4 — libs/apps)
- sqlite: 3.51.3 → 3.53.0 (autoconf-3510300 → 3530000, SHA256 verified)
- udisks: 2.10.1 → 2.11.1 (SHA256 verified)
- upower: 1.90.6 → 1.91.2 (SHA256 verified)
- wl-clipboard: 2.2.1 → 2.3.0 (SHA256 verified)
- xorgproto: 2024.1 → 2025.1 (SHA256 verified)
- zathura-pdf-poppler: 0.3.3 → 0.3.4 (SHA256 verified)

#### Desktop (batch 3 — X11/libs/apps)
- libusb: 1.0.27 → 1.0.29 (SHA256 verified)
- libx11: 1.8.10 → 1.8.13 (SHA256 verified)
- libxau: 1.0.11 → 1.0.12 (SHA256 verified)
- libxext: 1.3.6 → 1.3.7 (SHA256 verified)
- libxfixes: 6.0.1 → 6.0.2 (SHA256 verified)
- libxml2: 2.15.2 → 2.15.3 (SHA256 verified)
- libxrandr: 1.5.4 → 1.5.5 (SHA256 verified)
- linux-pam (desktop): 1.7.0 → 1.7.2 (matches base/linux-pam, SHA256 verified)
- lua: 5.4.7 → 5.4.8 (5.4.x stable; 5.5.0 is new major — staying on 5.4, SHA256 verified)
- mako: 1.10.0 → 1.11.0 (SHA256 verified)
- polkit: 125 → 127 (SHA256 verified)

#### Desktop (batch 2 — libs)
- icu: 76.1 → 78.3 (2 major versions, SHA256 verified)
- json-glib: 1.10.6 → 1.10.8 (SHA256 verified)
- kitty: 0.46.1 → 0.46.2 (SHA256 verified)
- libass: 0.17.3 → 0.17.4 (SHA256 verified)
- libblockdev: 3.2.1 → 3.4.0 (minor series bump, SHA256 verified)
- libde265: 1.0.15 → 1.0.18 (SHA256 verified)
- libevdev: 1.13.3 → 1.13.6 (SHA256 verified)
- libnotify: 0.8.4 → 0.8.8 (SHA256 verified)
- librsvg: 2.62.0 → 2.62.1 (SHA256 verified)
- libtiff: 4.7.0 → 4.7.1 (SHA256 verified)

#### Desktop (batch 1 — libs/apps)
- bolt: 0.9.8 → 0.9.11 (SHA256 verified)
- dbus: 1.16.0 → 1.16.2 (SHA256 verified, matches base/edge)
- djvulibre: 3.5.28 → 3.5.29 (SHA256 verified)
- elogind: 255.5 → 255.22 (URL tag uses `V` prefix, SHA256 verified)
- gdk-pixbuf: 2.42.12 → 2.44.6 (minor series bump, SHA256 verified)
- gtk4: 4.22.1 → 4.22.2 (SHA256 verified; 4.23 is dev)

#### Desktop (fonts/text)
- harfbuzz: 14.0.0 → 14.1.0 (SHA256 verified)
- noto-fonts: 2025.03.01 (noto-monthly-release-25.3.1) → 2026.04.01 (noto-monthly-release-2026.04.01, SHA256 verified)
- pango: 1.56.1 → 1.56.4 (SHA256 verified from download.gnome.org)

#### Desktop (graphics/wayland)
- libinput: 1.31.0 → 1.31.1 (SHA256 verified from freedesktop gitlab)
- libxkbcommon: 1.11.0 → 1.13.1 (2 major bumps, SHA256 verified)
- mesa: 26.0.4 → 26.0.5 (SHA256 verified from mesa.freedesktop.org)
- vulkan-headers: 1.4.341 → 1.4.349 (SHA256 verified)
- vulkan-loader: 1.4.348 → 1.4.349 (SHA256 verified)
- xwayland: 24.1.9 → 24.1.10 (SHA256 verified from xorg)

#### Desktop (audio/multimedia)
- flac: 1.4.3 → 1.5.0 (major version bump, SHA256 verified from xiph)
- gstreamer: 1.28.1 → 1.28.2 (SHA256 verified)
- gst-plugins-base: 1.28.1 → 1.28.2 (SHA256 verified)
- gst-plugins-good: 1.28.1 → 1.28.2 (SHA256 verified)
- libogg: 1.3.5 → 1.3.6 (SHA256 verified from xiph)
- pipewire: 1.6.2 → 1.6.3 (SHA256 verified from GitHub)

#### Edge
- ca-certificates: 2025.12.02 → 2026.03.19 (match network/ recipe, SHA256 verified from curl.se)
- coreutils: 9.7 → 9.10 (SHA256 verified)
- curl: 8.12.1 → 8.19.0 (SHA256 verified)
- dbus: 1.16.0 → 1.16.2 (SHA256 verified)
- device-mapper (LVM2): 2.03.28 → 2.03.39 (SHA256 verified)
- dhcpcd: 10.1.0 → 10.3.1 (match network/ recipe, SHA256 verified)
- e2fsprogs: 1.47.2 → 1.47.4 (SHA256 verified)
- jq: 1.7.1 → 1.8.1 (SHA256 verified)
- kernel-edge: 6.6.130 → 6.6.134 (LTS point release, SHA256 verified; install paths updated for new version)
- kmod: 33 → 34 (SHA256 verified)
- libcap: 2.73 → 2.78 (SHA256 verified)
- ncurses: 6.5 → 6.6 (SHA256 verified)
- nftables: 1.1.1 → 1.1.6 (SHA256 verified from netfilter.org)
- openssh: 10.0p1 → 10.3p1 (match network/ recipe, security fix, SHA256 verified)
- openssl: 3.5.5 → 3.5.6 (3.5.x LTS, SHA256 verified)
- readline: 8.2.13 → 8.3 (SHA256 verified)
- wireguard-tools: 1.0.20210914 → 1.0.20260223 (SHA256 verified)
- zlib: 1.3.1 → 1.3.2 (SHA256 verified)

#### AI
- crun: 1.22 → 1.27 (SHA256 verified)
- go: 1.26.1 → 1.26.2 (SHA256 verified from go.dev)
- huggingface-hub-cli: 1.9.0 → 1.11.0 (SHA256 verified)
- llama-cpp: b8664 → b8815 (build tag bump, SHA256 verified)
- nccl: 2.29.7 → 2.30.3 (URL tag v2.30.3-1, SHA256 verified)
- ollama: 0.20.2 → 0.20.7 (SHA256 verified)
- podman: 5.8.1 → 5.8.2 (SHA256 verified)
- python-transformers: 5.5.0 → 5.5.4 (SHA256 verified)
- rocm: 7.2.1 → 7.2.2 (SHA256 verified)

#### Browser
- brave: 1.91.9 → 1.91.64 (SHA256 verified from GitHub tarball)
- chromium: 147.0.7727.49 → 147.0.7727.101 (SHA256 remains TODO — tarball ~6GB)
- falkon: 25.12.3 → 26.04.0 (KDE release-service bump, SHA256 verified)
- firefox: 149.0 → 149.0.2 (SHA256 verified from mozilla.org)
- librewolf: 149.0-1 → 149.0.2-2 (SHA256 verified from codeberg)
- midori: 11.6.4 → 11.6.5.1 (SHA256 verified from GitHub tarball)
- vivaldi: 7.9.3970.45 → 7.9.3970.55 (SHA256 verified from .deb; pre_build command updated)
- zen-browser: 1.19.6b → 1.19.8b (SHA256 verified from GitHub tarball)

### Fixed

#### Base
- zlib 1.3.2: corrected SHA256 `d7a0654783a4...` → `bb329a0a2cd02...` (prior hash did not match actual tarball at recipe URL; would have broken download verification)
- binutils: URL fixed (`binutils-2.46.tar.xz` returned 404 → `binutils-2.46.0.tar.xz`; GNU changed 2.46 tarball naming to include patch digit) + version field `2.46` → `2.46.0` + SHA256 corrected to match actual tarball (`80c3fe2a...` → `d75a94f4...`)
- pkgconf: version `3.0.0` → `2.5.1` (3.0.0 does not exist upstream, URL returned 404; prior bump was erroneous — latest pkgconf is 2.5.1). SHA256 corrected against actual tarball.
- util-linux 2.42: SHA256 corrected `38bef8cb64da4...` → `3452b260bbaa7...` (prior hash did not match actual tarball at recipe URL; would have broken download verification)

#### Database
- redis7: license `RSALv2+SSPLv1` → `LicenseRef-RSALv2 OR SSPL-1.0` (valid SPDX expression; RSALv2 has no SPDX identifier, SSPLv1 is `SSPL-1.0`)

#### Root
- ifran.cyml: version `2026.3.10` → `1.3.0` (upstream release format; prior tag did not exist), SHA256 populated (was TODO placeholder), cross-reference to marketplace/ifran.cyml corrected (was .toml)

### Known Issues (flagged for review)

- libcap-ng: recipe at 0.8.5 (released 2023). Upstream latest is 0.9.3 but redhat.com mirror stops at 0.8.5 and GitHub archive tarballs lack pre-generated `configure` script (only `autogen.sh` present). Bumping requires adding autotools to build deps and running `autogen.sh` in pre_build — left at 0.8.5 pending decision.
- cyrius (base recipe): recipe at 0.9.0 with empty SHA256 and `release_asset = "cc2"`. Upstream at 5.1.12 and compiler renamed cc2 → cc5. Bumping requires updating version + release_asset name + filling SHA — deferred, needs coordinated change across recipes that depend on cyrius.
- kybernet (base recipe): recipe at 0.9.0 with empty SHA256 (TODO). Upstream at 1.0.1. Release asset exists but SHA needs manual verification from release tarball.
- gvisor: recipe pinned to literal string `"latest"` with rolling-release URL pointing to `/release/latest/x86_64/runsc`. SHA256 populated but will drift silently with each upstream release. Either pin to a specific version tag or document this behavior.
- agnos-kernel: recipe at 1.0.0 (bumped previously); GitHub API returns no tags for `MacCracken/agnos-kernel` — recipe `github_release` points to `MacCracken/agnos` (different repo). Unable to verify independently via curl.

#### Desktop
- fontconfig: URL fixed (freedesktop.org/.../release/ returned 404) → gitlab.freedesktop.org generic package endpoint; SHA256 updated from working tarball
- gtk3: version `3.24.52` → `3.24.43` (3.24.52 does not exist upstream — latest stable 3.24.x is 3.24.43; prior bump was erroneous; SHA256 corrected)

### Audited

#### Database
- postgresql17 17.9 — current upstream (major=17, latestMinor=9 per postgresql.org versions.json), SHA256 populated
- redis7 7.4.8 — current upstream 7.x stable, SHA256 verified against release tarball
- pgvector 0.8.2 — current upstream, SHA256 verified against release tarball

#### Python
- python3.12 3.12.13 — current upstream, SHA256 populated

#### AI (at current upstream, SHA256 populated)
- cni-plugins 1.9.1, conmon 2.2.1, jupyter-server 2.17.0, lapack 3.12.1, onnxruntime 1.24.4, openblas 0.3.32, python-numpy 2.4.4, python-pandas 3.0.2, python-pytorch 2.11.0, python-safetensors 0.7.0, python-scipy 1.17.1, slirp4netns 1.3.3, vllm 0.19.0, vulkan-compute-tools 1.4.341, yajl 2.1.0, nvidia-cuda-toolkit 12.8.1

#### Base (toolchain at current upstream)
- gcc 15.2.0 (SHA256 verified against upstream tarball), glibc 2.43 (SHA256 verified)

#### Base (GCC deps — all current, SHA256 verified)
- gmp 6.3.0, mpfr 4.2.2, mpc 1.3.1, bc 7.0.3

#### Base (build tools at current upstream, SHA256 verified)
- make 4.4.1, gawk 5.4.0, bison 3.8.2, flex 2.6.4, automake 1.18.1, libtool 2.5.4, gperf 3.3

#### Base (interpreters at current upstream)
- perl 5.42.2 (5.42.x stable; 5.43.x is dev)

#### Base (core utilities at current upstream)
- sed 4.9, grep 3.12, findutils 4.10.0, diffutils 3.12, patch 2.8

#### Base (filesystem/storage at current upstream, SHA256 verified)
- util-linux 2.42 (SHA corrected — see Fixed), e2fsprogs 1.47.4, dosfstools 4.2, eudev 3.2.14, kmod 34.2

#### Base (common libraries at current upstream, SHA256 verified)
- attr 2.5.2, acl 2.3.2, expat 2.7.5, libffi 3.5.2, libseccomp 2.6.0, libargon2 20190702 (upstream EOL), libnghttp2 1.68.1, libpipeline 1.5.8

#### Base (init/system tools at current upstream)
- procps-ng 4.0.6, psmisc 23.7, sysvinit 3.14, sysklogd 2.7.2, inetutils 2.6, iproute2 6.19.0

#### Base (auth/security at current upstream, SHA256 verified)
- shadow 4.19.4, sudo 1.9.17p2, audit 4.0.2

#### Base (small libraries at current upstream)
- json-c 0.18 (tag json-c-0.18-20240915), libaio 0.3.113, libmnl 1.0.5, ncurses 6.6, readline 8.3, gdbm 1.26, freetype 2.14.3

#### Base (shell/text tools at current upstream)
- bash 5.3, less 692, man-db 2.13.1

#### Base (build/network/firmware at current upstream)
- cmake 4.3.1, curl 8.19.0 (matches edge), dbus 1.16.2 (matches edge), grub 2.14, intel-ucode microcode-20260227

#### Base (compression/archive at current upstream)
- bzip2 1.0.8 (upstream end-of-life at 1.0.8), cpio 2.15, gzip 1.14, lz4 1.10.0, tar 1.35, xz 5.8.3 (SHA256 verified), zlib 1.3.2 (SHA256 corrected above), zstd 1.5.7

#### Edge (at current upstream)
- avahi 0.8, bash 5.3 (SHA256 verified), busybox 1.37.0, cryptsetup 2.7.5 (recipe tracks v2.7 LTS path), eudev 3.2.14, iproute2 6.19.0, tpm2-tools 5.7, tpm2-tss 4.1.3, util-linux 2.40.4 (recipe tracks v2.40 LTS path)

#### Desktop (audio/multimedia at current upstream)
- alsa-lib 1.2.15.3, alsa-utils 1.2.15.2, bluez 5.86, cups 2.4.16, ffmpeg 8.1, libvorbis 1.3.7, wireplumber 0.5.14

#### Desktop (graphics/wayland at current upstream)
- glslang 16.2.0, libdrm 2.4.131, wayland 1.25.0, wayland-protocols 1.48

#### Desktop (fonts/text at current upstream)
- cairo 1.18.4, fcft 3.3.3, fribidi 1.0.16, pixman 0.46.4

#### Desktop (batch 1 — current upstream, SHA256 populated)
- atk 2.38.0, cliphist 0.7.0, duktape 2.7.0, eudev 3.2.14, foot 1.26.1, fuzzel 1.14.1, glib 2.88.0, gobject-introspection 1.86.0, graphene 1.10.8, greetd 0.10.3, helix 25.07.1

#### Desktop (batch 2 — current upstream)
- imv 5.0.1, lcms2 2.18, libatasmart 0.19 (upstream unmaintained), libepoxy 1.5.10, libheif 1.21.2, libjpeg-turbo 3.1.4.1, libplacebo 7.360.1, libsass 3.6.6 (newer v1.0.1/v2.0 tags appear pre-release), libsndfile 1.2.2, libspectre 0.2.12

#### Desktop (batch 3 — current upstream)
- libva 2.23.0, libxcb 1.17.0, libxdmcp 1.1.5, libxi 1.8.2, libxrender 0.9.12, mpv 0.41.0, mtdev 1.1.7, pcre2 10.47

#### Desktop (batch 4 — current upstream)
- poppler 26.04.0, sassc 3.6.2, scdoc 1.9.7, simde 0.8.2, tllist 1.1.0, tuigreet 0.9.1, utf8proc 2.11.3, wlroots 0.20.0, x265 4.1, xcb-proto 1.17.0, xxhash 0.8.3, yazi 26.1.22, zathura-djvu 0.2.11

#### Desktop (batch 1 flagged — no action)
- girara 0.4.5: recipe URL exists but upstream switched to date-based versioning (latest: 2026.02.04). Keeping at 0.4.5 for now; bumping requires URL format rework
- agnos-desktop 2026.3.25: local/AGNOS-native, no upstream to verify

#### Desktop (batch 3 flagged — no action)
- nvidia-driver: recipe at 570.133.07; upstream latest production stable is 595.58.03. Bumping proprietary NVIDIA drivers requires careful version selection (branch/ML/beta distinctions). Flagged for deliberate decision.

#### Desktop (batch 4 flagged — no action)
- zathura: recipe at 0.5.14 but upstream pwmt.org switched to date-based versioning (latest: 2026.03.27). Same issue as girara. Bumping requires URL format rework.

#### Edge (local builds — no upstream)
- agnos-edge-agent 2026.3.11, esp32-agent 2026.3.18, glibc 2.42 (local build), secureyeoman-edge 2026.3.18

#### Sandbox (local builds — no upstream)
- sy-agnos-init 2026.3.18, sy-agnos-nftables 2026.3.18, sy-agnos-rootfs 2026.3.18

#### Network
- ca-certificates 2026.03 (cacert-2026-03-19.pem) — current upstream
- iw 6.17 — current upstream (kernel.org)
- libnl 3.12.0 — current upstream
- networkmanager 1.51.4 — current stable (rc1/rc2 exist but not tracking pre-releases)
- openssh 10.3p1 — current upstream
- rsync 3.4.1 — current upstream
- wget 1.25.0 — current upstream
- wpa-supplicant 2.11 — current upstream

### Version Bumps

#### Base
- agnos-kernel: 0.9.0 → 1.0.0 (first stable release, SHA256 verified from release asset)

#### Marketplace
- agnos-kernel: 0.9.0 → 1.0.0 (status updated from pre-release to stable, SHA256 verified)

## [0.1.0] - 2026-04-05

### Added

- Migrated all recipes from agnosticos/recipes/:
  - base: 116 recipes (LFS toolchain, kernel, core libs)
  - desktop: 112 recipes (Wayland, PipeWire, GPU, fonts, apps)
  - marketplace: 109 recipes (AGNOS crates + consumer apps)
  - ai: 25 recipes (CUDA, ONNX, PyTorch, whisper, llama.cpp)
  - edge: 31 recipes (fleet, IoT, minimal profile)
  - network: 9 recipes (nftables, iproute2, wireless)
  - browser: 8 recipes (Firefox ESR, Chromium, Zen, Falkon)
  - python: 4 recipes
  - database: 3 recipes
  - sandbox: 3 recipes
  - synapse.toml (root-level LLM management recipe)
- Migrated build-order.txt (224 packages in dependency order)

### Version Bumps

#### Security-critical (base)
- openssh: 10.2p1 → 10.3p1 (shell injection fix)
- xz: 5.8.2 → 5.8.3 (CVE buffer overflow fix)
- zlib: 1.3.1 → 1.3.2 (security audit fixes)
- linux: 6.6.130 → 6.6.132 (LTS point release)

#### Base
- binutils: 2.45 → 2.46
- glibc: 2.42 → 2.43
- gnupg: 2.4.8 → 2.4.9
- grub: 2.12 → 2.14
- gawk: 5.3.2 → 5.4.0
- perl: 5.42.1 → 5.42.2
- pkgconf: 2.5.1 → 3.0.0
- shadow: 4.19.0 → 4.19.4

#### Desktop
- mesa: 26.0.3 → 26.0.4
- wayland: 1.24.0 → 1.25.0
- wayland-protocols: 1.47 → 1.48
- pipewire: 1.4.11 → 1.6.2
- harfbuzz: 13.2.1 → 14.0.0
- fontconfig: 2.16.0 → 2.17.1
- gtk3: 3.24.43 → 3.24.52
- vulkan-loader: 1.4.341 → 1.4.348
- poppler: 26.03.0 → 26.04.0

#### Network
- openssh: 10.0p1 → 10.3p1 (security fix)
- ca-certificates: 2025.12 → 2026.03
- iw: 6.9 → 6.17
- libnl: 3.11.0 → 3.12.0

#### Desktop (continued)
- ffmpeg: 7.1.1 → 8.1 (major version bump)

#### Browser
- firefox: 140.9.0 → 149.0 (switched from ESR to standard release)
- chromium: 146.0.7680.169 → 147.0.7727.49 (SHA256 TODO — tarball too large)
- brave: 1.90.79 → 1.91.9
- zen: 1.19.5b → 1.19.6b
- falkon: 24.12.3 → 25.12.3
- midori: 11.5.1 → 11.6.4

#### AI
- llama-cpp: b8579 → b8664
- ollama: 0.18.3 → 0.20.2
- vllm: 0.18.0 → 0.19.0
- rocm: 6.4.0 → 7.2.1
- python-pandas: 3.0.1 → 3.0.2
- python-safetensors: 0.5.3 → 0.7.0
- python-transformers: 5.4.0 → 5.5.0
- huggingface-hub-cli: 1.8.0 → 1.9.0
- jupyter-server: 2.15.0 → 2.17.0
- vulkan-compute-tools: 1.4.309 → 1.4.341
- cni-plugins: 1.6.2 → 1.9.1
- conmon: 2.1.12 → 2.2.1
- crun: 1.20 → 1.22
- slirp4netns: 1.3.1 → 1.3.3

### Added (post-migration)

- marketplace/cyrius.toml — Cyrius self-hosting systems language and compiler toolchain (v0.1.0, pre-release)
- marketplace/agnos-kernel.toml — AGNOS sovereign kernel written in Cyrius (v0.9.0, pre-release)

### Fixed (P-1 Recipe Hardening)

#### License audit — 139 recipes fixed
- Added missing SPDX `-only` suffix to bare GPL/LGPL identifiers across all categories
- base/bzip2.toml: `BSD` -> `BSD-3-Clause` (invalid SPDX identifier)
- base/intel-ucode.toml: `Intel` -> `LicenseRef-Intel` (non-standard SPDX)

#### Structural fixes — 94 recipes fixed
- marketplace: Moved `install` block from `[security]` to `[build]` in 93 recipes (TOML parser would silently misplace the install step)
- edge/secureyeoman-edge.toml: Same `install` block fix

#### Field completeness — 60 recipes fixed
- Added missing `release = 1` and `arch = "x86_64"` to 60 recipes (4 base, 56 desktop)

#### synapse.toml structural fix
- Added missing `[package]` table header
- Added missing `[security]` section with standard hardening flags

#### Browser hardening — 4 recipes fixed
- firefox.toml, falkon.toml, midori.toml, zen.toml: `relro` -> `fullrelro`, added `bindnow`

#### SHA256 placeholders — 2 recipes fixed
- browser/chromium.toml: `sha256 = "VERIFY"` -> `sha256 = ""` with `# TODO` comment
- browser/firefox.toml: same fix

#### Header comment fixes — 3 recipes
- marketplace/murti.toml, salai.toml, tanur.toml: `Scaffolded` -> `Released` status

#### Other fixes
- marketplace/sutra-community.toml: Added missing `build = []` in `[depends]`

### Known Issues (flagged for review)

#### build-order.txt
- Actual line count is 224, not 309 as README states
- base/bazaar not listed (not toolchain — possible oversight)
- Three packages duplicated across base/ and desktop/: dbus, linux-pam, eudev
- Dependency ordering concerns: zstd before lz4, gawk before mpfr, coreutils before gmp

#### Recipes needing attention
- marketplace/stiva.toml: Uses `GPL-3.0-or-later` (all others use `-only` — verify intent)
- marketplace/sutra-community.toml: Empty `hardening = []` (noarch module pack — may be correct)
- edge/dbus.toml: License `AFL-2.1` — D-Bus is dual-licensed AFL-2.1 OR GPL-2.0-or-later
