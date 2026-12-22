# Plumbset command line

IFC model checking from the command line and in CI: **IDS requirements, EXPRESS schema validation, the
buildingSMART implementer rules, clash detection, quantity takeoff, version compare and BCF issues**, for
IFC2x3, IFC4 and IFC4.3 models. The same engines run in the browser at **[plumbset.app](https://plumbset.app)**.

This repository holds the release binaries. Download the archive for your platform from
[Releases](https://github.com/Huckcity/plumbset-cli/releases/latest) and check it against `SHA256SUMS`.

| Platform | Archive |
|---|---|
| Linux x86-64 (static) | `plumbset-linux-x86_64.tar.gz` |
| Linux ARM64 (static) | `plumbset-linux-aarch64.tar.gz` |
| macOS Apple silicon | `plumbset-macos-arm64.tar.gz` |
| macOS Intel | `plumbset-macos-x86_64.tar.gz` |
| Windows x86-64 | `plumbset-windows-x86_64.zip` |

```sh
plumbset info model.ifc
plumbset validate model.ifc --json                     # schema + implementer rules; exit 1 on errors (--strict: warnings too)
plumbset ids requirements.ids model.ifc                # exit 1 when a requirement fails, 2 for an invalid IDS
plumbset clash architecture.ifc mep.ifc --tolerance 0.01 --json     # Pro
plumbset qto model.ifc --json                                       # Pro
plumbset diff issue1.ifc issue2.ifc --json                          # Pro
plumbset bcf issues.bcf --write issues-3.0.bcf --version 3.0        # reading is free, writing is Pro
plumbset licence install PLS1...
```

Every command that takes a model also reads `.ifczip`, the zipped IFC that Revit, ArchiCAD and Tekla export,
without unzipping it first (from v0.2.3).

Free: `info`, `validate`, `ids`, `geom`, reading BCF. Pro, Team, CI and Site plans unlock the rest:
**[plumbset.app/pricing](https://plumbset.app/pricing/)**. In CI, set `PLUMBSET_LICENSE` to a CI or Site key.

## How accurate is it?

Every engine is judged against an independent reference on public files (IfcOpenShell, buildingSMART's
official IDS and validation test suites, BCF-XML test files, the authoring tools' own quantities):
**[plumbset.app/accuracy](https://plumbset.app/accuracy/)**.

## GitHub Actions

```yaml
- uses: Huckcity/plumbset-cli@v0.2.3
  with:
    models: models/*.ifc
    ids: bep/requirements.ids
    fail-on: validate,ids   # default: ids
```

Plumbset is proprietary software by ALGD LTD (company number NI744090, Omagh, Northern Ireland); use is
governed by the [terms](https://plumbset.app/terms/). Support: support@plumbset.app.
