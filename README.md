# Git Upload for Termux

A Debian package that installs the `git-upload` command in Termux. It uploads a file, folder, or ZIP archive contents to a GitHub repository using your existing GitHub CLI authentication.

## Install

Download the latest `.deb` from GitHub Actions artifacts or Releases, then install it:

```bash
dpkg -i git-upload_1.0.0_all.deb
```

Dependencies: `bash`, `gh`, `unzip`, `coreutils`, and `findutils`.

## Syntax

```bash
git-upload [filepath] [unzip|no] [repo-url] [destination]
```

The destination is optional. If omitted, files go to the repository root.

## Examples

Upload ZIP contents into `assets/winter`:

```bash
git-upload ~/storage/downloads/Archive.zip unzip https://github.com/OWNER/REPO assets/winter
```

Upload a folder into the repository root:

```bash
git-upload ~/storage/downloads/MyAssets no https://github.com/OWNER/REPO
```

Upload one file into `docs`:

```bash
git-upload ~/storage/downloads/README.txt no https://github.com/OWNER/REPO docs
```

Upload a ZIP as a ZIP file without extracting:

```bash
git-upload ~/storage/downloads/Archive.zip no https://github.com/OWNER/REPO backups
```

## Safeguards

- Uses `gh auth` and the repository's default branch.
- Checks ZIP integrity before extracting.
- Preserves directory structures.
- Creates new files and updates existing files using their current GitHub file SHA.
- Reports per-file failures and an upload summary.
- Keeps the original ZIP if extraction or any upload fails.
- Deletes the original ZIP only after every file succeeds in `unzip` mode.
- Cleans up temporary extraction data.
- Does not force-push or rewrite repository history.

Repository URLs must use `https://github.com/OWNER/REPO`; an optional `.git` suffix is accepted.

## Build

GitHub Actions builds `git-upload_1.0.0_all.deb` and publishes it as an artifact. Pushing a tag such as `v1.0.0` also creates a GitHub Release with the package attached.
