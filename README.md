# Git Upload for Termux

A Termux-native Debian package that uploads a file, folder, or ZIP archive contents to a GitHub repository using your existing GitHub CLI authentication.

## Install

Download the latest successful GitHub Actions artifact or a GitHub Release, then install it from Termux:

```bash
dpkg -i git-upload_1.0.4_all.deb
```

Dependencies: `bash`, `gh`, `git`, `unzip`, `coreutils`, and `findutils`.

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

## Git-based upload and verification

- The uploader clones the target repository's default branch using your existing `gh` authentication.
- It copies the requested files into the clone, stages them with Git, creates one commit, and pushes normally.
- It verifies that the pushed branch points to the commit and checks each uploaded file's Git blob SHA.
- Large files travel through Git rather than being passed to `jq` or the GitHub Contents API.
- Output is one result per file: `PUT: path` or `NOT PUT: path`.
- The original ZIP is never deleted. Temporary clone and extraction files are cleaned up.
- If the push is rejected by branch protection, permissions, network failure, or a repository size limit, files are reported as `NOT PUT`.

