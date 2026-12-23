# Git Upload for Termux

Provides \`git-upload\` and \`github-upload\`. Both reuse your existing \`gh\` authentication. Uploads use the GitHub Contents API directly and never clone the destination repository.

Install: \`dpkg -i git-upload_1.0.5_all.deb\`

Dependencies: bash, gh, jq, coreutils, findutils; unzip for ZIP mode.

## Upload
\`\`\`bash
git-upload [filepath] [unzip|no] [repo-url] [destination]
git-upload ~/storage/downloads/photo.png no https://github.com/OWNER/REPO
git-upload ~/storage/downloads/Folder no https://github.com/OWNER/REPO assets
git-upload ~/storage/downloads/Archive.zip unzip https://github.com/OWNER/REPO assets/winter
\`\`\`
Existing files are updated using their current blob SHA. Files are handled independently and failures are reported as NOT PUT. Original files and ZIP archives are preserved. The Contents API makes one commit per file; GitHub applies API size limits.

## Create repositories
Public:
\`\`\`bash
github-upload repo my-project
\`\`\`
Private:
\`\`\`bash
github-upload repo my-project private
\`\`\`
