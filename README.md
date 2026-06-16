# scoop-rastray

Scoop bucket for [`rastray`](https://github.com/balangyaoejuspher/rastray) — a
blazing-fast static analysis CLI for security, dependency, and performance
audits.

## Install

```powershell
scoop bucket add rastray https://github.com/balangyaoejuspher/scoop-rastray
scoop install rastray
```

## Updates

```powershell
scoop update
scoop update rastray
```

The manifest is bumped automatically on every `rastray` release tag, and Scoop's
`autoupdate` block lets `scoop update` resolve new versions even if the manifest
file in this repo lags by a few minutes.

## Platforms

The manifest pulls the matching release zip from the upstream GitHub release:

| platform        | archive                                                |
| --------------- | ------------------------------------------------------ |
| Windows x86_64  | `rastray-v<version>-x86_64-pc-windows-msvc.zip`        |

macOS and Linux are not covered by Scoop. Use the [Homebrew tap](https://github.com/balangyaoejuspher/homebrew-rastray)
or the [shell installer](https://github.com/balangyaoejuspher/rastray#installation)
instead.

## Source of truth

The canonical manifest lives in the main repo at
[`dist/scoop/rastray.json`](https://github.com/balangyaoejuspher/rastray/blob/main/dist/scoop/rastray.json).
This bucket mirrors that file verbatim. Issues, feature requests, and pull
requests should be opened against the main repo, not this bucket.

## License

The manifest itself is licensed MIT OR Apache-2.0, matching `rastray`.
