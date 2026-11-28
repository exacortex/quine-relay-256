# Quine Relay 256 — Verification & Audit Summary

**Date:** 2026-11-28 (v3.4 offline 3-lap verification)  
**Verified 3-Lap Image ID (v3.4):** `sha256:037ba6d312c82219f990d2a77bd461222e68d91fb72107f1eef2100b6c366f54` (`qr256-v34-verify`, Ubuntu 26.04, non-root `USER qr` `uid=1001`)  
**Seed & Post-Verification Scope:** `QR.aj` (`54,812 B`, `sha256: 6dedce9be57f19ad30f58fe19de301f528f3edd53f49753c8e7fbb5b2812c01c`, `QR.asy` `708,033 B`, ROMs `45,787` / `49,987` / `45,456 B`) fixes Step `#108 Kipple` (`a` stack + `< /dev/null`, 3-way stdin invariance verified), renames `K (ngn/k)` to `K` (executable A–Z assertion passed), and hardens `src/gen-aj.rb` ROM guard. `QR.aj`, `LANGUAGES.md`, `Makefile`, `Dockerfile`, `.github/workflows/main.yml`, `src/*` (except `README.md.gen.rb`), and `vendor/*` are byte-identical to the verified image; `SHA256SUMS`, `proof/*`, docs, charts/GIF, and `tools/` demo-size constants were synced with Lap A/B/C measurements post-verification.

---

## 1. Accounting (128 + 128 = 256)

This fork keeps all **128** languages of Yusuke Endoh's Ubuntu 26.04 `mame/quine-relay` on the same upstream tools and pairs them with **128** additions in this fork running on canonical third-party upstream compilers and interpreters. Every step's generated payload was rewritten for strict A–Z ordering, and 11 Makefile commands differ in flags or build layout from upstream (`ALGOL 68`, `AspectJ`, `BeanShell`, `C#`, `F#`, `FORTRAN77`, `Lazy K`, `Nim`, `Objective-C`, `Shakespeare`, and `Visual Basic`). Seven fork-added names (`Zig`, `Elvish`, `Hare`, `CLIPS`, `Racket`, `newLISP`, plus restored `Maxima`) also appear in upstream's `code-gen-pool.rb` staged for Ubuntu 26.10; all templates here are independent rewrites.

| Component | Count | Status |
|---|---:|---|
| `mame/quine-relay` Ubuntu 26.04 base | **128** | All **128** languages run on the same upstream tools |
| Restored historical `mame/quine-relay` languages | **16** | `A+`, `AspectC++`, `Boo`, `CDuce`, `Dafny`, `eC`, `Falcon`, `Generator Scripting Language`, `GNU Smalltalk`, `Gri`, `Julia`, `Lisaac`, `Maxima`, `nesC`, `Parrot asm (PASM)`, `UCBLogo` (`16 / 19` historical retirees) |
| Unbounded Malbolge (`Malbolge Unshackled`) | **1** | CC0 `Unshackled.c` / `Unshackled-20.c` (dual-interpreter parity and stdin-invariance verified across empty, 100 KB random, and 2 MB flooded stdin) |
| Additional third-party upstream languages | **111** | Canonical upstream compilers/interpreters only |
| **Total (`RunSteps`)** | **256** | **Strict A–Z** (`Out of order: 0`, entry `#1 AspectJ`, single numeric wrap `#243 zsh -> #244 6502 asm`) |

Every step is listed openly in [LANGUAGES.md](../LANGUAGES.md) with full composition and `vendor/` provenance in [RECORDS.md](../RECORDS.md).

### Key Engineering Details
- Every entry in `vendor/` is either inherited from `mame/quine-relay` (all 13 helper scripts match upstream byte-for-byte) or a canonical third-party upstream source/reference implementation (`0` custom fork esolang interpreters). See [RECORDS.md](../RECORDS.md) for the list of GCC/C99 build-compatibility patches and `/usr/local/bin` wrappers in `Dockerfile`.
- Uses upstream `gfortran` (`FORTRAN77` -> `Fortran90`), `gzip -cd` (`Gzip`), pure `[]()!+` charset `JSFuck`, `vendor/ook-to-bf.rb` + `vendor/bf.rb` (`Ook!`), `vendor/wasi-runtime.js` + `wat2wasm` (`WebAssembly`), and `vendor/unlambda.rb` (`Unlambda`).
- `src/gen-aj.rb` + `src/engine_body.java` emit a lean pure-code `QR.aj` seed with zero ASCII-art padding (`~214 B/step`), while `src/code-gen.rb` compacts `Asm6502` printable runs into `.byt "..."` strings (excluding `"`/`\`) and raises `ARM64Asm` `.ascii` chunks from `{1,60}` to `{1,4000}`.
- Compresses `Julia` (`QR.jl`) with deterministic LZ77 (skipping `[`, `\`, `]` tokens so `Jasmin#check` bracket balance and downstream `dc` remain intact) and packs `Uxntal` (`QR.tal`, `136,364 B`) via raw-byte `@z` plus in-Uxn Base64 decoding (`45,456 B` ROM in v3.4).
- Encodes `Ion` (`QR.ion`, `240,287 B` -> `QR.ijs` `209,458 B` -> `QR.janet` `208,118 B`) using variable concatenation across 4,000-byte single-quoted chunks, escaping all ten Redox `ion` syntax characters (`' \ $ @ [ ] { } ( )`) so escaped strings and harsh punctuation payloads propagate cleanly through Step 98 (`Ion -> J`).
- `#108 Kipple` (`QR.kpl`, `514,971 B` -> `QR.kg`, `241,785 B`) in v3.4 stores payloads on stack `a` and runs `cipple QR.kpl < /dev/null > QR.kg`, preventing `cipple` from loading stdin onto its input stack `i` and eliminating the interactive-TTY hang found during pre-email auditing.
- Default Docker `CMD` launches `tools/relay_ui.py` for an animated terminal visualizer with a bold `256` card on interactive TTY runs and hands off cleanly to unmodified `make check -j 10000` (detaching child stdin to `/dev/null` in both modes) when non-TTY (`CI=true`, `NO_COLOR`, `--plain`, or redirected stdout). (`--demo` clearly marks itself a simulated preview using measured Lap A sizes.)

---

## 2. Deterministic Engine, Order, & 16-bit Hardware/VM Checks

- **Order & uniqueness**: `256` unique `RunSteps` (`225` `GenSteps`, `224` code-generating entries), all `128` upstream languages present, `16 / 19` restored historical languages present, executable A–Z check in `src/LANGUAGES.md.gen.rb` (`Out of order: 0`, only wrap at `#243 zsh -> #244 6502 asm`).
- **Differential engine check (v3.4 verified)**: `self() == QR.aj` byte-for-byte, **Phase 1 `exact=224/224`, `fails=0`**, **Phase 2 Java chain `check()`s `224/224` passed** and Ruby-vs-Java parity (`QR.asy` = `708,033 B`).
- **Generator determinism**: `cd src && rake` inside the Ubuntu 26.04 Docker image reproduces `QR.aj` byte-identically; ROM guards validate before writing `QR.aj` and fail immediately if `xa`, `z80asm`, or `uxnasm` is missing from `PATH`.
- **16-bit `< 64,000 B` ROM limits (`src/gen-aj.rb` + `src/vm-exec.rb`, v3.4 verified)**:
  - `6502 asm` (`xa` + `sim65`): `45,787 B / 65,012 B` (`guard < 64,000 B`, `spare = 19,225 B`, `0.02s`, `exact=true`)
  - `Z80 asm` (`z80asm` + `tnylpo`): `49,987 B / 64,991 B` (`guard < 64,000 B`, `spare = 15,004 B`, `0.01s`, `exact=true`)
  - `Uxntal` (`uxnasm` + `uxncli`): `45,456 B / 65,280 B` (`guard < 64,000 B`, `spare = 19,824 B`, `0.10s`, `exact=true`)

---

## 3. Full Offline Proof, Harsh Mutation Canary, & `strace` Laps (v3.4, `--network=none`, `USER qr`, `129.0 min` across 3 `make` laps / `129.9 min` wall clock)

1. **Lap A (`make all` + `SHA256SUMS` + Kipple 3-way stdin + UI checks, offline `--network=none`)**:
   - **256 / 256 PASS** in **`1,848s` (`30.8 min`)** (wrapper duration `1,864s`; `430,970,327 B` / `411.0 MiB` total source bytes across all 256 steps)
   - `diff -s QR.aj QR2.aj` -> `Files QR.aj and QR2.aj are identical` (`54,812 B`, `sha256: 6dedce9be57f19ad30f58fe19de301f528f3edd53f49753c8e7fbb5b2812c01c`)
   - `SHA256SUMS` -> `256` entries generated (`sha256: 327aa64b30b92a06c8fa3c812c20d13d5498243d5a88785c34ca313316ceb9fa`), verified **256 / 256 PASS** in Lap C
   - Live stdin & visualizer UI checks: `#108 Kipple` 3-way stdin invariance (`< /dev/null`, `printf`, `/dev/urandom` -> byte-identical `QR.kg`, `KIPPLE_STDIN_INVARIANT=OK`); `tools/relay_ui.py --plain` with non-empty stdin **PASS** (`PLAIN_STDIN_RC=0`); `python3 tools/relay_ui.py < /dev/null` non-TTY fallback **PASS** (`NONTTY_RC=0`); `script -qec "python3 tools/relay_ui.py --demo --fast" /dev/null` real PTY demo **PASS** (`PTY_DEMO_RC=0`)
   - Supplemental artifact checks verified on v3.4 Lap C outputs (`trace/qr-files.tar`):
     - `QR.jsfuck` -> `16,631,347 B`, `0` characters outside `[]()!+\n`
     - `Malbolge Unshackled` -> `QR.mb` (`3,062,113 B`) has 8 startup cells that decode to Malbolge's `'/'` op at load time, while output `QR.wl` (`160,628 B`, `sha256: 56879c18f5baaed8f7bb91c1eaffb2104aa0e9d5c9400ecc34d253b48a149f7c`) is invariant across empty stdin, `100 KB` random bytes, and `2 MB` `yes hello` with byte-identical parity on both `unshackled` (`Unshackled.c`) and `unshackled20` (`Unshackled-20.c`) (`MALBOLGE_V34_6WAY_PARITY=OK`)
     - All **`128 / 128`** fork steps invariant to stdin (`#108 Kipple` verified stdin-invariant in v3.4 Lap A alongside the `127` other fork steps)
2. **Lap B (In-image rebuild + harsh engine-mutation test: `"bad op "` -> `"Q'$@{( "` in `src/engine_body.java`)**:
   - In-image rebuild (`cd src && rake`) produced byte-identical `QR.aj` (`REGEN_IDENTICAL=YES`, `sha256: 6dedce9b...`).
   - Mutated canary `QR.aj` (`54,815 B`, `sha256: e3ea5beaaec897e205caaf672d1eb31fa7101c1960b3dbbfd4daad81c086da0b`, `CANARY_IN_QR_AJ=1`; ROM guards `45,830 B` / `50,080 B` / `45,608 B`, all `< 64,000 B`)
   - Full `make` -> **PASS** in **`1,790s` (`29.8 min`)**, `CANARY_ROUNDTRIP=OK`, `QR2.aj` preserves the canary marker (`CANARY_QR2_HAS_MARK=1`)
   - **All `256 / 256` `SHA256SUMS` hashes changed** (`seed QR.aj + 255 intermediate files`; `STEP_HASH_CHANGED=256 UNCHANGED=0 MISSING=0`)
3. **Lap C (Full-build `strace` audit on `qr256-v34-trace`)**:
   - Full `make` -> **PASS** in **`4,101s` (`68.4 min`)**, `ROUNDTRIP=OK`, **256 / 256** `SHA256SUMS` match (`SUMS_OK=256 FAILED=0`)
   - `3,924` total rows in `audit.tsv` across `256` steps (`256` Makefile rules), including **`2,474` flagged findings** (`READ-FOREIGN: 852`, `WRITE-ODD: 1,060`, `RENAME: 562`): **`0` critical violations** (noting `strace` traces file opens/execs rather than `read`/`write` syscalls, which was tested separately by the stdin sweeps)
   - **`12` benign cross-step `QR*`/`qr*` accesses** (excluding Zig stdlib `std/*/sqrt.zig`):
     - Persistent `.NET` `VBCSCompiler` build server started during `C#` later compiling `Dafny`'s code (4 reads attributed to `C#`, 3 to `Dafny`)
     - `Scala` probing for a file named `QR`
     - `.NET` (`C#`, `Visual Basic`) and `Gleam` steps reading their own committed project files (`qr_cs/QR.csproj`, `qr_vb/QR.vbproj`, `qrgleam/gleam.toml`)
     - `make`'s final `diff` check reading `QR.aj`
   - **Additional benign runtime artifacts noted in `audit.tsv`**: `Grain` (`#80`) writing `QR.wasm` before the later WebAssembly step overwrites it; `bash` heredoc temp file (`/tmp/sh-thd.*`, matching upstream's heredoc pattern); `Euphoria` opening `QR.ex` read-write; `Murex` running `man -w`/`systemctl` at startup and writing a `/tmp` cache file.

---

## 4. Technical Notes & Upstream Tool Invocations

- **Classic 10-trit Malbolge caveat**: Because strict A–Z ordering puts the `M` section at several hundred kilobytes, step 127 uses `Malbolge Unshackled` rather than classic 10-trit Malbolge (whose `59,049`-cell limit remains unbroken in classic Malbolge).
- **Upstream `mame/quine-relay` tool invocations (documented for auditors inspecting the Makefile)**:
  - **Self-operand input**: `sed` (`sed -E -f QR.sed QR.sed`), `Mustache` (`mustache QR.mustache QR.mustache`), `XSLT` (`<?xml-stylesheet ... href=''?>`, `xsltproc QR.xslt`)
  - **Side file passed to next command**: `Ook!` (`ruby vendor/ook-to-bf.rb QR.ook QR.ook.bf && ruby vendor/bf.rb QR.ook.bf`)
  - **Environment variable or flag shaping output**: `bc` (`BC_LINE_LENGTH=4000000 bc -q`), `MiniZinc` (`--soln-sep ''`), `Promela` (`spin -T`), `Jq` (`jq -r -n -f QR.jq`)
  - **External echo or data decompression**: `Execline` (`foreground { echo -n ... }` here; upstream uses `echo "..."`), `Gzip` (`gzip -cd QR.gz`)
  - **Inherited exit-code note**: `dc` (`dc QR.dc > QR.dhall || true`, marked `XXX` upstream).
- **11 stdlib zlib unpacker steps**: Upstream uses zlib nowhere; 7 adapted upstream steps (`C#`, `CoffeeScript`, `Elixir`, `F#`, `Go`, `Groovy`, `Tcl`) + 4 fork additions (`Mathics`, `PowerShell`, `V`, `Zig`) unpack via their own language's standard library zlib/deflate implementation (zero external decompression binaries).
- **Memory & peak file size**: `Piet` (`QR.ppm`) peaks at `165,166,482 B` (`157.52 MiB`); `Shakespeare` (`gcc -O0` on `QR.spl.c` compiled from `28,855,230 B` / `27.5 MiB` `QR.spl`) peaks near `~21 GB` RSS (`>= 24 GB` VM RAM required).
