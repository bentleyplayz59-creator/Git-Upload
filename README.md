# Git Upload for Termux

One command, `git-upload`, handles both file uploads and GitHub repository creation. It reuses your existing `gh` authentication. Uploads use the GitHub Contents API directly and never clone the destination repository.

Install: `dpkg -i git-upload_1.0.7_all.deb`

Dependencies: bash, gh, jq, coreutils, findutils; unzip for ZIP mode.

## Upload files

```bash
git-upload upload [filepath] [unzip|no] [repo|OWNER/REPO|GitHub URL] [destination]
git-upload upload ~/storage/downloads/photo.png no my-project
git-upload upload ~/storage/downloads/Folder no my-project assets
git-upload upload ~/storage/downloads/Archive.zip unzip my-project assets/winter
```

The original positional upload syntax remains supported:

```bash
git-upload ~/storage/downloads/photo.png no my-project
git-upload ~/storage/downloads/Archive.zip unzip dummy
```

A repository name alone (such as `dummy`) automatically uses the account authenticated with `gh`. The optional destination is a path inside the repository. Existing files are updated using their current blob SHA. Files are handled independently and failures are reported as NOT PUT. Original files and ZIP archives are preserved. The Contents API makes one commit per file; GitHub applies API size limits.

## Create repositories

Public by default:

```bash
git-upload repo my-project
```

Private:

```bash
git-upload repo my-project private
```

There is no separate `github-upload` command.
