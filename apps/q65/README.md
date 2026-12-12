# Q65.APP - Q65 decoder mode (15 / 30 / 60 s), receive only

Q65 decoder for the radio's DECODE screen, T/R period 15, 30 or 60 s, submodes A..E: every period
is captured to the SD card and decoded while the next one is captured; WSJT-X style lines
(`HHMM SNR  DT FREQ :  MESSAGE`, `HHMMSS` for 15 and 30 s), SNR in the WSJT-X 2500 Hz convention.
Blind decodes are reported through `@SPOT`. The app does not transmit.

**Choosing the mode.** The submode is the one the owner sets on the radio (DECODE › SET ›
SUBMODE, read from `@MODECFG` before every decode); the period is set in `Q65.CFG`:

```
period=30
```

The radio's audio is 8 kHz, so the widest submodes do not fit: Q65-15D and 15E cannot be decoded
(their 65 tones span 3.5 and 6.9 kHz), nor can 30E except with tone 0 below about 320 Hz; the app
window says so when one is selected. Everything else decodes: 15A-C, 30A-D, 60A-E.

`Q65.CFG` is optional, one `key=value` per line; the app reads it at start:

| Key | Meaning | Default |
|---|---|---|
| `period` | T/R period, s: `15`, `30` or `60` | `60` |
| `sub` | submode `A`..`E` for decoding, instead of the radio's SUBMODE setting | the radio's |
| `flo`, `fhi` | tone-0 search range, Hz (span at most 1200 Hz) | 600, 1800 |
| `cap` | capture length, s (15 s: 14; 30 s: 26..29; 60 s: 52..57) | 14 / 28 / 55 |
| `expect` | a message to look for when the blind decode fails, e.g. `expect=CQ GB3MHZ JO02`; up to three lines (see below) | none |

An older file that starts with a number is still read as `fmin fmax [capture_s]`.

**Template matching (known messages).** A strong signal can still fail the blind decode when the
path distorts it: a microwave beacon that drifts several Hz during the frame and arrives a second
time, Doppler-shifted, by aircraft scatter, puts strong energy on the wrong tones. When no sync
candidate decodes blind, the decoder checks the candidates against up to four known messages:

- up to three `expect=` lines from `Q65.CFG` (e.g. the beacons you listen for), and
- the last blind decode, kept in `Q65LAST.TXT` (so it survives a restart), unless it is one of them.

```
period=30
expect=CQ GB3MHZ JO02
expect=CQ GB3SCX IO90
expect=CQ GB3VHF JO01
```

All of them are checked in the same pass, so more messages cost almost no time. They must be standard
messages (`CQ <call> <grid4>` and the like) sent in the mode being decoded (period and submode), with
tone 0 inside `flo`..`fhi`. A line that is not a message the encoder can make is shown as `(bad)` in
the `Q65B TPL` line at start and is not used, but still takes one of the three places.

For each of the 63 data symbols it asks whether the known message's tone is one of the two
strongest of the 65, searching ±2 bins in frequency and up to ±20 Hz of linear drift over the frame.
At least 32 of 63 is a match. Measured on GB3MHZ (Q65-30B, IC-9700): the real message under drift
and a second path matched 57-59 while the blind decode failed; messages that differ in one character
matched at most 22, and captures with no Q65 in them at most 9. A match is shown with `(T)` after the
message, logged as `Q65B RESULT template=1 match=<n>`, and not spotted; every check logs its best
score per sync candidate as `Q65B TEMPLATE ... tpl=<i> match=<n> drift_hz=<Hz>` (`tpl`: 0.. in the order of
the `expect=` lines, then the last decode).

A template match only says that the expected message is there: it cannot read a different one. It
helps distorted signals, not weak ones - in plain noise below the blind decoder's limit the tone
ranks are too noisy to reach 32.

**No transmitting.** The beacon and QSO mode were removed from this app (their code made room for
template matching in the IC-9700's app window); the radio's beacon and QSO controls do nothing in
Q65.

## Sources and origin

| Files | Origin | License |
|---|---|---|
| `q65_705.c`, `q65beacon_cb.h`, `stubs.c` | the app (used for both radios): capture, SD-backed decoder callbacks, display, logs | GPL-3.0-or-later |
| `q65enc.c/.h` | Q65 encoder after WSJT-X `lib/qra/q65/` (`genq65.f90`, `q65.c`, `qracodes.c`, code tables `qra15_65_64_irr_e23.c`) | GPL-3.0-or-later |
| `decoder/q65beacon/` | the decoder (Rust, `no_std`): streaming low-memory port of the WSJT-X Q65 decode path for the 15, 30 and 60 s periods, submodes A..E (at 8 kHz all but 15D/15E) - one-window FFT front end, Costas sync, fast-fading metric, QRA belief propagation, WSJT-X SNR | GPL-3.0-or-later |
| `decoder/mfsk-core-0.10.1-icap.patch` | changes to the **mfsk-core** crate 0.10.1 by its authors, <https://github.com/jl1nie/mfsk-core>, a Rust port of the WSJT-X modes: `no_std` build of the Q65 parts and a per-row fast-fading metric. The decoder uses its QRA(15,65) code tables, fast-fading tables, CRC and Q65 message unpacking. `decoder/build_decoder.sh` downloads the unmodified crate from crates.io (checksum-pinned) and applies the patch | GPL-3.0-or-later |
| [`../digi-common/`](../digi-common/) | spotting glue, `msg77.c` (message packing for the templates) | GPL-3.0-or-later |
| `q65_split705.ld`, `q65_split9700.ld`, `mkapp_split.py`, `build.sh` | link scripts, packer and build script (below) | GPL-3.0-or-later / MIT (packer) |
| [`host/`](host/) | PC test tools: a simulated radio that runs the app and the decoder, and a test-signal generator (not part of `Q65.APP`) | GPL-3.0-or-later |

Q65 and the QRA codes: Nico Palermo **IV3NWV**, Joe Taylor **K1JT**, Steve Franke **K9AN** and the
WSJT Development Group. Derived from **WSJT-X**, (c) Joe Taylor K1JT et al., GPL-3.0
(<https://wsjt.sourceforge.io/>).

## License

**GPL-3.0-or-later** ([`LICENSE`](LICENSE)). Copyright (c) 2026 Dawid SQ6EMM; WSJT-X parts
(c) K1JT, IV3NWV et al.; mfsk-core (c) its authors.

## Build

1. **Decoder library** (Rust nightly, pinned in `decoder/q65beacon/rust-toolchain.toml`; needs
   network access for the toolchain, mfsk-core and the crates in `Cargo.lock`):

   ```sh
   cd decoder && sh build_decoder.sh
   # or, in the official Rust container image:
   docker run --rm -v "$PWD/decoder":/work -w /work rust:1 sh build_decoder.sh
   ```

   The paths matter for a byte-identical result: the release library was built with this
   directory mounted at `/work` (the crate at `/work/q65beacon`, as in the `docker` line). Built
   elsewhere, the decoder is the same code, but symbol hashes - and so the order of functions in
   `Q65.APP` - differ.

2. **App** (Arm GNU toolchain `arm-none-eabi-gcc`, the release builds use 12.2.rel1; Python 3):

   ```sh
   sh build.sh          # -> build/705/Q65.APP (IC-705), build/9700/Q65.APP (IC-9700)
   ```

   The app file `q65_705.c` is compiled for size as Thumb code on both radios (it is not the hot
   path; the decoder library is).

### Why Q65 is built differently from the other apps

The other apps are one relocatable image (`../../tools/app.ld`, `../../tools/mkapp.py`) that the
loader can place anywhere. Q65 does not fit that way: its code and data fill the app window, so its
read-only data and log buffers go into the app data region. Such a **split image** is linked at
fixed addresses, per radio, and is packed by [`mkapp_split.py`](mkapp_split.py).

The addresses in the two link scripts are the **ICAP app memory of the loader** on each radio - the
window an app is loaded into and the data region it gets as heap, the same memory `icap_mem_info()`
and `icap_heap()` report to any app at run time. They are not addresses of firmware code or data.

| Radio | Link script | App window (segment 1) | App data region (segment 2, then heap) |
|---|---|---|---|
| IC-705 | `q65_split705.ld` | `0x20831000`, 80 KiB | `0x207F0000`, 240 KiB |
| IC-9700 | `q65_split9700.ld` | `0x207F6000`, 76 KiB | `0x209AD080`, 296 KiB |

Because the layout belongs to a loader build, the IC-9700 image also carries the id of the loader
build it was linked for (`--fw` in `build.sh`). A firmware release that moves the app memory needs
these values updated.
