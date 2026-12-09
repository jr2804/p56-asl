# p56-asl

<!-- BANNER: 21:9 hero image, centered, width=100% -->

**p56-asl** is a Python library and CLI for measuring active speech level (ASL)
according to [ITU-T Rec. P.56](https://www.itu.int/rec/T-REC-P.56) — the standard
used in telecom voice-quality testing. It combines a Rust core with Python
bindings, giving you both a programmatic API and a scriptable command-line
tool.

> Unlike most P.56 implementations, this one is **bit-exact with the ITU
> reference C code** (validated against G.191 test vectors) while remaining
> MIT-licensed and pip-installable.

<!-- markdownlint-disable MD033 -->
<p align="center">
  <a href="https://pypi.org/project/p56-asl/"><img alt="PyPI" src="https://img.shields.io/badge/pypi-p56--asl-3776ab?logo=python"></a>
  <a href="https://jr2804.github.io/p56-asl/license/"><img alt="License" src="https://img.shields.io/badge/license-MIT-green.svg"></a>
  <a href="https://github.com/jr2804/p56-asl/actions"><img alt="CI" src="https://github.com/jr2804/p56-asl/actions/workflows/ci.yml/badge.svg"></a>
</p>
<!-- markdownlint-enable MD033 -->

---

## What problem does this solve?

A P.56 active speech level meter is easy to get almost right and hard to get
exactly right. The result depends on details that are easy to miss: normalizing
integer samples by the true bit depth, carrying filter state across blocks, the
histogram margin, and the hangover that bridges pauses inside speech. Implement
it yourself and you usually get a plausible number that differs slightly from
the reference — or from the tool the other lab used.

`p56-asl` is an independent Rust implementation that is **bit-exact with the
ITU reference C code** and validated against the G.191 test vectors. It exposes
the same core through a pip-installable Python API and a CLI, under an MIT
license.

## Contents

- [Features](#features)
- [Installation](#installation)
- [Quick start](#quick-start)
  - [CLI](#cli)
  - [Python API](#python-api)
- [Validation](#validation)
- [Limitations](#limitations)
- [Documentation](#documentation)
- [Development](#development)
- [License](#license)

## Features

- **Bit-Exact P.56 Compliance**: Validated against ITU-T G.191 reference test
  vectors — the same algorithm telecom labs use.
- **Extended Measurement Mode**: Measures above full-scale signals (up to +40 dB)
  with automatic calibration — the standard P.56 cannot do this.
- **Three Interfaces**: Python library, CLI tool, and direct Rust API — use
  whatever fits your pipeline.
- **Streaming by Design**: The CLI reads WAV data in blocks and the meter carries
  its state, so memory use is bounded rather than proportional to file length.
- **Flexible I/O**: Reads any format [soundfile](https://python-soundfile.readthedocs.io/)
  supports (WAV, FLAC, OGG) and resamples to 16 kHz automatically when needed.

## Installation

```bash
pip install p56-asl
```

Requires Python 3.13+.

## Quick start

### CLI

```bash
p56-asl measure tests/data/speech_normal_24bit.wav
```

```text
File: tests/data/speech_normal_24bit.wav
Sample rate: 16000 Hz
Channel 1:
  Active speech level: -25.02 dB
  Activity factor:     90.0 %
  RMS level:           -25.48 dB
  DC level:            +0.000277
  Peak positive:       +0.980772
  Peak negative:       -0.612966
  Peak abs:            +0.980772
  Samples:             105472
```

Add `--format json` for machine-readable output, `--pre-filter nb|swb|fb`
for a P.56 protection filter, and `--channels 1,2` for multi-channel files.
`p56-asl calibrate speech.wav 3.01 speech_plus_3db.wav` writes a +3.01 dB
copy. See the [CLI reference](https://jr2804.github.io/p56-asl/reference/cli/)
for all options.

### Python API

```python
from p56_asl import ActiveSpeechLevelMeter
import soundfile as sf

# Read a mono WAV file
samples, sr = sf.read("input.wav", dtype="float32")

# Measure active speech level
meter = ActiveSpeechLevelMeter(sample_rate=sr)
meter.process_block(samples)
result = meter.finish()

print(f"ASL: {result.active_speech_level_db:.2f} dB")
print(f"Activity factor: {result.activity_factor:.2%}")
```

## Validation

The conformance suite compares the meter with `sv56demo` reference logs from
ITU-T G.191, shipped in `tests/data/*.log.ref`, and with the P.501 Annex D
corpus levels and gain-linearity checks at ±30 dB and ±60 dB. No throughput
benchmark is published: the verified claim is numerical agreement with the
reference, not speed.

## Limitations

- ASL is a level metric, not a speech-quality or intelligibility score.
- The Python meter is float-only: pass `float32` or `float64` arrays; integer
  audio is normalized at the WAV-reader boundary.
- The CLI does not expose extended mode (`auto_calibrate=True`) or the raw
  `PreFilter`/`Resampler` classes; those are library-only.

## Documentation

Full documentation with API reference, architecture decisions, and the P.56
method explanation is available at:

→ **[jr2804.github.io/p56-asl](https://jr2804.github.io/p56-asl)**

## Development

```bash
git clone https://github.com/jr2804/p56-asl.git
cd p56-asl
mise dev          # install tools + deps
mise test         # run test suite
mise lint         # ruff + ty + codespell
mise docs-serve   # live preview at http://localhost:8000
```

Pre-commit hooks, contributing guidelines, and the full tech stack are
documented in the [Contributing guide](https://jr2804.github.io/p56-asl/contributing/).

## License

MIT — see the [license page](https://jr2804.github.io/p56-asl/license/) for
details.
