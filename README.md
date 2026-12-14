# cereb

Small Python command for san list across TLS certificates, written so the output can be committed and diffed.

cereb - san list for TLS certificates, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/gomyx/cereb
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cereb sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
cereb [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
cereb [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
cereb [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
cereb [pass] certificate #4: intermediate certificates must be sent by the server; client
cereb [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
cereb [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
cereb [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
cereb [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
cereb [repair] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- main: work in progress.
