# I6Pull

[![Offline checks](https://github.com/Bender1011001/cm551-i6pull/actions/workflows/ci.yml/badge.svg)](https://github.com/Bender1011001/cm551-i6pull/actions/workflows/ci.yml)
[Source](src/I6Pull.cs) · [Design limits](SAFETY.md) · [Protocol notes](docs/protocol.md) · [MIT license](LICENSE)

A C# diagnostic reader for the Cummins CM551 controller used in Dodge Ram 5.9 L trucks with the Bosch VP44 pump. I6Pull requests named parameters through an INLINE 6 adapter and records each result as one line of JSON.

The most useful starting point is the **offline test harness**. It compiles the production source and exercises its request and frame checks without opening an adapter.

For the other side of the investigation, [follow 28 pump commands from a drive](https://bender1011001.github.io/cm551-calibration-lab/). I6Pull reads named parameters. The interactive study uses a separate recording to check how the controller updated its output.

## Run the offline checks

On Windows with the .NET Framework 4 compiler, run this from the repository root.

```powershell
powershell.exe -NoProfile -File tests/run_safety_gates.ps1
```

Expected last line for this revision is `36 checks, 0 failed`. The [PowerShell script](tests/run_safety_gates.ps1) builds a library and runs the [C# tests](tests/SafetyGates.cs) against the compiled code. The same tests run in GitHub Actions.

## What the checks establish

The reader restricts the requests it constructs and the transport frames it sends. The two checks operate at different points in the program. A catalog entry alone does not authorize a request.

The [catalog](catalog/chr0000_reads.csv) lists 667 records. Some are excluded by policy and a controller may decline others. The number of catalog rows is therefore an upper bound for a single pass over the list.

**Hardware status.** The current checks exercise the code in isolation. Earlier captures predate the current restrictions. This build has not been revalidated against a live controller. See [SAFETY.md](SAFETY.md) for the scope and known limits.

## File workflow

| Stage | Input | Output |
|---|---|---|
| [Reader](src/I6Pull.cs) | [Parameter catalog](catalog/chr0000_reads.csv) | JSON Lines with one record per result |
| [Packer](python/pack_dump.py) | Saved JSON Lines | Packed JSON |
| [Decoder](python/decode_tune.py) | Packed file and [metadata](catalog/chr0000_meta.json) | Decoded tables |
| [Comparison](python/diff_ecm.py) | Two packed files | Differences between records |

For a ready-to-run offline example, [VP44 Tune](https://github.com/Bender1011001/vp44tune) includes two redacted sample files and a graphical editor. The [CM551 Calibration Lab](https://github.com/Bender1011001/cm551-calibration-lab) explains why record counts, table counts and individual cell differences need separate checks.

## Windows build

[build.bat](build.bat) builds the x86 executable with the .NET Framework compiler. The optional hardware interface depends on the vendor's 32-bit RP1210 driver. Run `I6Pull.exe --help` to see the available options without connecting. This repository distributes source only.

For existing captures, the Python utilities run from the repository root.

```bat
python python\pack_dump.py dump.jsonl dump.json
python python\decode_tune.py --meta catalog\chr0000_meta.json --a dump.json --html maps.html
python python\diff_ecm.py dump.json dumpB.json
```

Treat captures and decoded files as private records. Use only on vehicles you own or are authorized to diagnose.
