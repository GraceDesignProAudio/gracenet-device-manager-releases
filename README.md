# GraceNet Device Manager

Finds Grace Design units on your network (m108, m701, m908, m905 mk2) and those connected by
USB, checks their firmware against Grace Design's firmware list, and updates them.

## Download

Get the newest version from **[Releases › Latest](../../releases/latest)**:

- **Windows 10/11:** `GraceNet-Device-Manager-<version>-Windows.exe`, a single signed program:
  no installer, just run it.
- **macOS 13 or later** (Apple Silicon and Intel): `GraceNet-Device-Manager-<version>-macOS.zip`.
  Unzip it and move **GraceNet Device Manager** to Applications.

Once installed, the app checks for newer versions by itself and offers to update with one click.

## For Grace Design: publishing a version

`latest.json` describes the newest version; installed apps read it at
`https://raw.githubusercontent.com/GraceDesignProAudio/gracenet-device-manager-releases/main/latest.json`.
The app files are attached to the releases, never committed (see `.gitignore`).

1. Build and sign both platforms in the gracenet-device-manager repository (its README,
   "Releasing a version").
2. Write `latest.json` with its tool, from the gracenet-device-manager folder, on each
   computer for its own file (pull this repository first; the other platform and the notes
   are kept when latest.json is already for the same version):
   - PC: `go run ./tools/appmanifest -windows dist\GraceNet-Device-Manager-<version>-Windows.exe -notes notes.txt -o ..\gracenet-device-manager-releases\latest.json`
   - Mac: `go run ./tools/appmanifest -macos dist/GraceNet-Device-Manager-<version>-macOS.zip -o ../gracenet-device-manager-releases/latest.json`
3. Here on GitHub: **Releases › Draft a new release**, tag `v<version>` (or **Edit** it to add
   the second file), attach the files **without renaming them**, add the notes, **Publish**.
4. Then commit and push `latest.json`. Installed apps offer the update within a day.

Publish the release before pushing `latest.json`, so the download links work the moment apps
see them. An app installs an update only if its checksum matches `latest.json` and it carries
the same code signature as the app already installed.
