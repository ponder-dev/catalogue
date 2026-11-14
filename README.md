# The PonderDev tool catalogue

`catalogue.json` lists every Just tool: its latest version, and for each
platform the download Just Tool Belt installs, with its sha256.
`catalogue.json.sig` is an Ed25519 signature over that file's exact bytes.
Each `<id>.json` is that tool's own `--describe`, as published with its release.

ponderdev.com serves these files unchanged at `ponderdev.com/tools/catalogue.json`
and `ponderdev.com/tools/<id>.json`. Just Tool Belt reads only that address,
and refuses a catalogue whose signature does not check against the key built
into it, or whose serial is older than one it has seen.

Everything here is a fact about a tool: a name, one job, a version, a file and
its checksum. Nothing in it tells anyone, or anyone's assistant, what to do.

The catalogue is built from the tools' public GitHub releases and signed on a
PonderDev machine, never in CI. `tools.json` is the list it is built from.

GPL-3.0-or-later, like the tools.
