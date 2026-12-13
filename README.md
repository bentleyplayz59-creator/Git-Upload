# Git Upload for Termux

A Termux-native Debian package that installs the `git-upload` command under the Termux prefix. It uploads a file, folder, or ZIP archive contents to a GitHub repository using your existing GitHub CLI authentication.

## Install

Download the latest successful GitHub Actions artifact or a GitHub Release, then install it from Termux:

```bash
dpkg -i git-upload_1.0.2_all.deb
```

Dependencies: `bash`, `gh`, `git`, `unzip`, `coreutils`, `findutils`, and `jq`.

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

## Upload detection and fallback

- The primary method uses the GitHub Contents API with Base64 generated directly from the file bytes, so binary assets are not treated as text.
- Every primary upload is checked against the remote Git blob SHA before it is reported as successful.
- If any file is missing or does not match, the uploader stages only those failed files in a temporary Git clone and attempts a normal Git commit and push.
- It verifies fallback uploads against GitHub again.
- Output is deliberately limited to one result per file: `PUT: path` or `NOT PUT: path`.
- The original ZIP is never deleted. Failed uploads can be retried without losing the source archive.
- Temporary files are cleaned up.

No uploader can guarantee success when GitHub is unavailable, permissions are missing, branch rules reject writes, or a file exceeds GitHub's size limits. The command reports `NOT PUT` rather than claiming an unverified upload succeeded.

## Build

GitHub Actions validates the script, builds the Termux Debian package, verifies its installed path and metadata, and publishes it as an artifact. Pushing a tag such as `v1.0.2` also creates a GitHub Release with the package attached.
