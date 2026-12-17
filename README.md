# kivos

I wrote kivos after the third time token map in color values broke a release; it is one Python file.

kivos - token map for color values, in Python


## Links

- [Releases](https://github.com/gomyx/kivos/releases) and [wiki](https://github.com/gomyx/kivos/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/kivos
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kivos sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
kivos [repair] color #1: named CSS colors differ slightly from X11 names with the sam
kivos [pass] color #2: alpha may be written as 0-1 or as a percentage
kivos [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
kivos [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
kivos [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
kivos [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
kivos [note] color #7: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kivos only handles token map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
