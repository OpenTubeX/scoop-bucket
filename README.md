# OpenTubeX Scoop bucket

OpenTubeX for Windows on x64 and ARM64, installed with [Scoop](https://scoop.sh).
The manifests install the official portable ZIP releases as a regular app, so
OpenTubeX gets a Start menu entry, notifications, and `opentubex://` links.

## Install

Add the bucket and install OpenTubeX:

```powershell
scoop bucket add opentubex https://github.com/OpenTubeX/scoop-bucket
scoop install opentubex/opentubex
```

Update it with `scoop update opentubex`, and remove it with
`scoop uninstall opentubex`.

OpenTubeX keeps its settings and data in `%APPDATA%\OpenTubeX`, like the Windows
installer. Updating or uninstalling leaves that folder in place, so delete it by
hand to remove your data.

## Channels

| Package             | Contents                                                 |
| ------------------- | -------------------------------------------------------- |
| `opentubex`         | The latest release                                       |
| `opentubex-nightly` | The latest nightly, or the latest release if it is newer |

Both packages use the same data folder, so install only one. To switch,
uninstall one and install the other. The nightly package appears as
**OpenTubeX Nightly** in the Start menu.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Update manifests** workflow then:

1. checks the release's Windows portable ZIPs against their SHA-256 digests;
2. updates the version, URLs, and checksums in `bucket/opentubex.json` for
   releases and in `bucket/opentubex-nightly.json` for releases and nightlies.
   The nightly manifest never moves to an older version;
3. installs each changed manifest with Scoop on x64 and ARM64, starts OpenTubeX,
   checks that it runs as an installed app, and uninstalls it;
4. commits the tested manifests to `main` in one GitHub-signed commit, unless
   `main` changed in the meantime.

You can also run the workflow manually. Without a `releaseTag` it uses the
latest release:

```sh
gh workflow run update.yml --repo OpenTubeX/scoop-bucket -f releaseTag=v0.37.3-nightly-2677
```

## Maintainer setup

- The workflows only use the automatic `GITHUB_TOKEN` and need no other secrets.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.

## Tests

The **Test manifests** workflow installs both manifests on x64 and ARM64 on
every push and pull request. To run the updater tests:

```sh
python3 -m unittest discover -s tests
```
