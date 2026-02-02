# Publish this repo to Doc-LD on GitHub

The plugin is packaged and committed locally. To add it as a **public repo** under [Doc-LD](https://github.com/orgs/Doc-LD/):

## Option A: GitHub CLI (recommended)

1. Re-authenticate if needed:
   ```bash
   gh auth login -h github.com
   ```
2. From this directory, create the repo and push:
   ```bash
   cd /Users/tj/Downloads/code/docld-claude-plugin
   gh repo create Doc-LD/docld-claude-plugin --public --source=. --remote=origin --push
   ```

## Option B: Create repo on GitHub, then push

1. Go to https://github.com/organizations/Doc-LD/repositories/new
2. Set **Repository name** to `docld-claude-plugin`, **Visibility** to **Public**. Do not add a README, .gitignore, or license (this repo already has them).
3. Create the repository, then run:
   ```bash
   cd /Users/tj/Downloads/code/docld-claude-plugin
   git remote add origin https://github.com/Doc-LD/docld-claude-plugin.git
   git branch -M main
   git push -u origin main
   ```

After publishing, the repo will be at: **https://github.com/Doc-LD/docld-claude-plugin**
