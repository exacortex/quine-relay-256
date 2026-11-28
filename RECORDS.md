# Quine Relay 256 — Design & Composition Notes

These notes document how [exacortex/quine-relay-256](https://github.com/exacortex/quine-relay-256) relates to Yusuke Endoh's upstream [`mame/quine-relay`](https://github.com/mame/quine-relay) without altering upstream's conventions or standards.

## Overview: Upstream Base + Fork Additions (128 + 128 = 256)

| Relay | Steps | Composition | Order | Verification |
|---|---:|---|---|---|
| [`mame/quine-relay`](https://github.com/mame/quine-relay) *(upstream original, 2013–2026)* | **128** | All 128 steps of Endoh's Ubuntu 26.04 relay | Hand-tuned (`Ruby -> ... -> Ruby`) | Upstream CI, Ubuntu 26.04 (`QR.rb` 13,664 B) |
| **[exacortex/quine-relay-256](https://github.com/exacortex/quine-relay-256)** *(this fork)* | **256** | **128** upstream Endoh languages (on the same tools) + **128** standalone fork additions | **Strict A–Z** (`AspectJ -> Asymptote -> ... -> Zsh -> 6502 asm -> A+ -> ... -> AspectC++ -> AspectJ`) | Offline `--network=none` non-root `USER qr` 3-lap v3.4 proof (`30.8 min` / `1,848s` `make all`, `QR.aj` `54,812 B` `53.5 KiB` `sha256: 6dedce9b...` == `QR2.aj`, **256/256** `SHA256SUMS`, `2,474` flagged / `3,924` `strace` rows, `0` critical; [proof](proof/)) |

## Composition & Scope

Upstream `mame/quine-relay` counts **128** steps by Yusuke Endoh's convention, and this fork follows the same spirit rather than re-scoring upstream's choices: all **128** languages of Endoh's Ubuntu 26.04 relay are kept on the same upstream tools, paired with **128** additions in this fork (**256** steps total). Where to draw boundaries between programming languages, formats, and dialects is ultimately a matter of taste, so every step is listed openly in [LANGUAGES.md](LANGUAGES.md).

1. **All 128 Ubuntu 26.04 upstream languages (`mame/quine-relay`)**: Run on the same upstream tools, keeping all 13 `vendor/` helper scripts byte-for-byte identical to upstream. Every step's generated payload was rewritten for strict A–Z ordering. Separately, 11 Makefile commands differ in flags or build layout from upstream (`ALGOL 68`, `AspectJ`, `BeanShell`, `C#`, `F#`, `FORTRAN77`, `Lazy K`, `Nim`, `Objective-C`, `Shakespeare`, and `Visual Basic`), and `zlib` (which upstream uses nowhere) is used in standard-library form by 7 adapted upstream steps (`C#`, `CoffeeScript`, `Elixir`, `F#`, `Go`, `Groovy`, `Tcl`) alongside 4 fork additions (`Mathics`, `PowerShell`, `V`, `Zig`). Detailed implementation notes are recorded in [proof/AUDIT.md](proof/AUDIT.md).
2. **All 128 fork additions (`this fork`)**:
   - Every addition runs on a canonical third-party upstream compiler or interpreter, passes no code on the CLI, does not read payload data from files or stdin (`#108 Kipple` fixed to stack `a` + `< /dev/null` in v3.4), writes strictly to stdout, and adds zero custom fork esolang runners to `vendor/`.
   - **16 / 19 historical `mame` retirees** restored (`AspectC++`, `Parrot asm (PASM)`, `Boo`, `Maxima`, `Gri`, `UCBLogo`, `GNU Smalltalk`, `Julia`, `Dafny`, `Generator Scripting Language`, `nesC`, `Lisaac`, `eC`, `CDuce`, `A+`, `Falcon`).
   - **Malbolge Unshackled** (unbounded ternary Malbolge via CC0 `Unshackled.c` / `Unshackled-20.c`; verified stdin-invariant across empty, 100 KB random, and 2 MB flooded stdin with dual-interpreter parity; startup cells still decode to `'/'` during load) — noting candidly that classic 10-trit Malbolge's `59,049`-cell limit remains unbroken in strict A–Z ordering.
   - **111 additional upstream-toolchain languages** (six of which — `Zig`, `Elvish`, `Hare`, `CLIPS`, `Racket`, and `newLISP` — plus restored `Maxima` also appear in upstream's `code-gen-pool.rb` staged for Ubuntu 26.10; all templates here are independent rewrites).

[LANGUAGES.md](LANGUAGES.md) lists all **256 steps** (`128 mame/quine-relay + 128 this fork`) in exact A–Z run order (`K` listed as `K`, with `ngn/k` in notes).

## Reproducibility, Hardware / VM Limits & `vendor/` Inventory

- **Deterministic rebuild scope**: Inside the Ubuntu 26.04 Docker image (matching the image's system `zlib` and with `xa`, `z80asm`, and `uxnasm` required on `PATH` for the ROM guard), `cd src && rake` reproduces `QR.aj` byte-identically. Outside that image, differing host `zlib` versions still produce a valid `QR.aj`, though its compressed size may differ slightly.
- **16-bit 64 KiB VMs (`< 64,000 B` hard guard in `src/gen-aj.rb` and `src/vm-exec.rb` validated before writing `QR.aj`; raises if assembler is missing)**:
  - `6502 asm` (`xa` + `sim65`): `45,787 B` / `65,012 B` limit (`spare = 19,225 B`, v3.4 verified)
  - `Z80 asm` (`z80asm` + `tnylpo`): `49,987 B` / `64,991 B` limit (`spare = 15,004 B`, v3.4 verified)
  - `Uxntal` (`uxnasm` + `uxncli`): `45,456 B` / `65,280 B` limit (`spare = 19,824 B`, v3.4 verified)
- **Pure stdout / end-to-end integrity checks**: v3.4 (`2026-11-28`) passed offline across three laps (`129.0 min` across 3 `make` laps / `129.9 min` wall clock: `30.8 min` `make all` + Kipple 3-way stdin invariance + UI checks, `29.8 min` in-image rebuild + harsh engine-mutation test `"bad op "` -> `"Q'$@{( "` changing all `256/256` `SHA256SUMS` entries — seed + 255 intermediate files — while preserving `QR.aj == QR2.aj`, and `68.4 min` full-build `strace` audit with `2,474` flagged `READ-FOREIGN`/`WRITE-ODD`/`RENAME` rows out of `3,924` total `audit.tsv` rows, `0` critical violations, `12` benign cross-step `QR*`/`qr*` reads, and all `128/128` fork steps stdin-invariant).
- **Complete `vendor/` & `Dockerfile` patch inventory**:
  - **13 byte-identical `mame/quine-relay` helpers**: `aheui.rb`, `ante.rb`, `bf.rb`, `blc.rb`, `false.rb`, `golfscript.rb`, `grass.rb`, `ook-to-bf.rb`, `subleq.rb`, `thue.rb`, `unlambda.rb`, `wasi-runtime.js`, `whitespace.rb`.
  - **Bundled upstream source / archives compiled by `vendor/Makefile`**: `ngnk-b9eeb91e.tar.gz` (K), `lci-0.10.5.zip` (LOLCODE), `npiet-1.3e.tar.gz` (Piet, building only `npiet npiet-foogol`), `cfunge-0.9.0.tar.bz2` (Befunge, CMake CMP0054 sed fix), `Acme-Chef-1.03.tar.gz` (Chef), `spl-1.2.1.tar.gz` (Shakespeare), `lazyk.c` (Lazy K, upstream source with `RDSTACK_SIZE = 10,000,000`), `Velato_0_1.zip` (Velato), and `Unshackled.c` / `Unshackled-20.c` (Malbolge Unshackled).
  - **`Dockerfile` build-compatibility fixes & wrappers**: GCC 15 / C99 compatibility patches for `UCBLogo` (`term.c`), `wren-cli`, `Io`, `cim`, `obnc` (`strlen("\0")`), `marst`, and `Taxi` (`-include` headers & `-DNO_GREETINGS`); `/usr/local/bin` launcher wrappers including `pyretc` (invoking `pyret-npm`'s compiler internals without interactive prompts) and SHA-256-pinned `fish.py` gist (`39` of `82` `curl` downloads SHA-256 pinned in `Dockerfile`).
  - **Zero** custom fork esolang interpreters.
