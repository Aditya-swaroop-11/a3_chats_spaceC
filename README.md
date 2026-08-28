# A3 Chat

This repository contains a single static HTML file: `a3_chats.html`.

Deployment instructions

1. Initialize a local git repository and commit the files:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

2a. Create a GitHub repository and push using the GitHub CLI:

```bash
gh repo create <OWNER>/<REPO_NAME> --public --source=. --remote=origin --push
```

2b. Or add a remote manually and push:

```bash
git remote add origin https://github.com/<OWNER>/<REPO_NAME>.git
git push -u origin main
```

3. The included GitHub Actions workflow will deploy the site to GitHub Pages automatically when you push to `main`.

Files added:

- `index.html` — redirect to `a3_chats.html` (so Pages serves content at `/`).
- `.github/workflows/pages.yml` — deploy workflow for GitHub Pages.

If you'd like, I can create the remote repository for you (requires GitHub token or CLI access), or run the git commands locally.
