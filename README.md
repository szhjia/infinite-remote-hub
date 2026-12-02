# Infinite Remote Hub

[Supported remotes](https://szhjia.github.io/infinite-remote-website/en/devices/) · [中文版本](README.zh-CN.md)

The independent remote-adaptation library for Infinite Remote. The first supported model is the Xiaomi Bluetooth Remote 2 Pro. New adapters use package format v2, with English/Chinese copy, brand artwork, explicit defaults and behavior. The validator also accepts legacy v1 packages. The tools require Python 3.10 or later and use only the Python standard library.

The GitHub repository is `szhjia/infinite-remote-hub`.

## Commands

```sh
python3 scripts/remote_hub.py validate
python3 scripts/remote_hub.py pack --output dist
python3 -m unittest discover -s tests -v
```

A ZIP contains one model folder with manifest/layout/input JSON, its front PNG, an optional brand PNG and guides. New app installations have no bundled remotes. Install Xiaomi from the resource library or import the ZIP directly. Updates require a higher release owned by the same source; another source cannot replace an installed model. Existing user mappings remain separate. `metadata.json` supplies bilingual setup and limitations for the source and website.

`validate` preflights the maintained models and bilingual metadata for subscription and website export. `pack` builds local installable ZIPs and includes guides and metadata when present.

## Explicit Synchronization

```sh
# Compare only; exits with status 1 when differences exist. The caller supplies the path.
python3 scripts/remote_hub.py sync-app --app /absolute/path/to/app
# Legacy explicit resource-copy utility; do not use it to rebundle models in production.
python3 scripts/remote_hub.py sync-app --app /absolute/path/to/app --write
# Export a self-contained source (catalog.json, packages/, assets/).
python3 scripts/remote_hub.py export-source --output /absolute/path/to/source
# The same exporter can produce an independent website snapshot.
python3 scripts/remote_hub.py export-web --output /absolute/path/to/website/public/hub
```

Do not connect the repositories through symlinks, submodules, or implicit sibling paths. After updating a model, validate and test it first, then synchronize explicitly and inspect the target repository's diff. Packaging fixes order, timestamps, and permissions so identical content produces identical SHA256 hashes. Referenced resources reject symlinks and path traversal. Export is local and explicit; it never publishes or creates a remote. The official subscription URL is `https://raw.githubusercontent.com/szhjia/infinite-remote-hub/main/catalog.json`; publication is a separate authorized operation: verify the export, commit and push catalog.json/packages/assets to the public hub repository, then check the public index and package hashes. A local export alone is not proof that the subscription is live. See [PROTOCOL.md](PROTOCOL.md) for exact package and source contracts.

Export into the existing source or website snapshot to retain files referenced by older catalogs. The unversioned Xiaomi ZIP at `packages/xiaomi-2-pro.zip` keeps the bytes published as `0.0.2`. Use the versioned package path from the new catalog for each subsequent release.

Before publishing, run the App contract tests from the App checkout with the absolute path to this repository's contract fixture and the Xiaomi ZIP path from the exported catalog. After changing the shared cases, copy the fixture explicitly to `Tests/RemoteDeskTests/Fixtures/package-contract.json` in the App checkout. Run the website checks against the explicitly exported website snapshot.

```sh
REMOTE_HUB_CONTRACT_PATH=/absolute/path/to/hub/tests/fixtures/package-contract.json \
REMOTE_HUB_PACKAGE_PATH='/absolute/path/to/source/packages/xiaomi-2-pro-<release>.zip' \
swift test --filter 'hubPackageUsesExistingModelReader|hubAndAppEnforceSharedManifestCases|updatedHubMicrophoneGuidance'
```

## Model Guides and Provenance

`models/xiaomi-2-pro/` contains Chinese and English guides plus `SOURCE.md`. [ADAPTING.md](ADAPTING.md) describes how to add a model, and [HARDWARE-TEST-TEMPLATE.md](HARDWARE-TEST-TEMPLATE.md) records physical-device testing.

Device artwork, source records, and third-party materials retain their original licenses and provenance. The project license does not replace or expand those rights.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=szhjia/infinite-remote-hub&type=Date)](https://star-history.com/#szhjia/infinite-remote-hub&Date)

## License

Copyright (C) 2026 Infinite Remote contributors.

This project is licensed under the [GNU General Public License, version 3 or (at your option) any later version](LICENSE) (`GPL-3.0-or-later`). Commercial use is permitted. When distributing the software or a derivative work, you must comply with the GPL's corresponding-source and same-license requirements.
