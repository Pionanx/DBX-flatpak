# DBX Flatpak Release Packaging

This repository packages the upstream DBX Linux GitHub Release `.deb` asset as
a Flatpak app. The GitHub workflow publishes both a single-file `.flatpak`
bundle to GitHub Releases and an updateable Flatpak repository to GitHub Pages.

Upstream project: <https://github.com/t8y2/dbx>

## Local Build

Install Flatpak tooling and the GNOME runtime:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user -y flathub org.flatpak.Builder org.gnome.Platform//49 org.gnome.Sdk//49
```

Build from the latest upstream release:

```bash
./scripts/build-flatpak.sh latest
```

Or build a specific upstream tag:

```bash
./scripts/build-flatpak.sh v0.5.45
```

The output is written to `dist/`:

```bash
flatpak install --user -y dist/DBX-0.5.45-x86_64.flatpak
flatpak run com.dbx.app
```

The script also prepares a static Flatpak repository under `dist/pages/`. For
local testing without GPG signing:

```bash
flatpak --user remote-add --if-not-exists --no-gpg-verify dbx dist/pages/repo
flatpak --user install -y dbx com.dbx.app
flatpak --user update com.dbx.app
```

## Updateable Flatpak Repository

After a successful workflow run, GitHub Pages serves:

- `https://pionanx.github.io/DBX-flatpak/dbx.flatpakrepo`
- `https://pionanx.github.io/DBX-flatpak/com.dbx.app.flatpakref`
- `https://pionanx.github.io/DBX-flatpak/repo/`

Enable GitHub Pages for this repository with source set to **GitHub Actions**.
Then users can add the remote and receive updates from future workflow runs:

```bash
flatpak remote-add --user --if-not-exists dbx \
  https://pionanx.github.io/DBX-flatpak/dbx.flatpakrepo
flatpak install --user dbx com.dbx.app
flatpak update --user com.dbx.app
```

For a production remote, configure GPG signing before sharing the URL:

1. Create a passphrase-less GPG key dedicated to this Flatpak repository.
2. Add the private key export to the repository secret
   `FLATPAK_GPG_PRIVATE_KEY`.
3. Add the key ID to the repository variable `FLATPAK_GPG_KEY_ID`, or to the
   secret `FLATPAK_GPG_KEY_ID`.

If signing is not configured, the workflow still publishes an unsigned
repository. Users must add it with `--no-gpg-verify`, which is only appropriate
for personal testing.

## GitHub Release

Run the `Build Flatpak Release` workflow manually and pass the upstream DBX
release tag, for example `v0.5.45`. You can also pass `latest`.

The workflow also runs every 6 hours. Scheduled runs resolve the latest upstream
DBX GitHub Release and only build when this packaging repository does not
already have the matching release tag.

The workflow:

1. Reads the upstream GitHub Release metadata.
2. Finds the `DBX_<version>_amd64.deb` asset.
3. Checks whether `dbx-<upstream-tag>` already exists in this repository.
4. Generates the Flatpak manifest with the asset URL and SHA256.
5. Builds `DBX-<version>-x86_64.flatpak` and an OSTree Flatpak repository.
6. Deploys the Flatpak repository to GitHub Pages.
7. Publishes the bundle to this repository under release tag
   `dbx-<upstream-tag>`.

Manual workflow runs enable `force` by default, so they can rebuild an existing
Flatpak release. Scheduled and push runs never force rebuilds.

## Flatpak Permissions

The manifest includes the permissions DBX needs for a desktop database client:

- Network access for database connections, SSH tunnels, AI providers, and
  plugin downloads.
- Wayland/X11 display access and IPC for the Tauri WebKitGTK UI.
- PulseAudio and DRI access for WebKit media and accelerated rendering.
- Documents, Downloads, Desktop, Pictures, and Videos folder access for
  imports, exports, SQL files, and local database files.
- Secret-service access for storing encrypted connection credentials.
- Notification and tray/appindicator D-Bus names for desktop integration.

Unrestricted host filesystem access and unrestricted device access are
intentionally not enabled.
