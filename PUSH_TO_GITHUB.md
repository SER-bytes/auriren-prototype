# Push `auriren-prototype` to GitHub

The repo is already initialized with one commit on `main`. Pick **one** of the two paths below.

> **Before you start** — in your terminal, run these once to clear leftover sandbox lock files and commit this instructions file:
> ```bash
> cd "/Users/sherenerajaratnam/Documents/Claude/Projects/Auri Sense"
> rm -f .git/*.lock
> git add PUSH_TO_GITHUB.md && git commit -m "Add GitHub push instructions"
> ```

---

## Path A — GitHub CLI (recommended, easiest)

### 1. Install `gh` (one time)

```bash
brew install gh
```

### 2. Authenticate (one time)

```bash
gh auth login
```

Choose: **GitHub.com** → **HTTPS** → **Login with a web browser**. Paste the one-time code into the browser.

### 3. Create the repo and push

```bash
cd "/Users/sherenerajaratnam/Documents/Claude/Projects/Auri Sense"
gh repo create auriren-prototype --public --source=. --remote=origin --push
```

For a private repo, swap `--public` for `--private`.

That's it — `gh` creates the GitHub repo, adds it as `origin`, and pushes `main`.

---

## Path B — Manual (no `gh`, uses a Personal Access Token)

### 1. Create the repo on GitHub

Go to https://github.com/new → name it **`auriren-prototype`** → **do not** initialize with README/license/.gitignore (we already have them) → Create.

### 2. Create a Personal Access Token (PAT)

https://github.com/settings/tokens → **Generate new token (classic)** → scope: `repo` → copy the token.

### 3. Push from terminal

Replace `YOUR_USERNAME` below:

```bash
cd "/Users/sherenerajaratnam/Documents/Claude/Projects/Auri Sense"
git remote add origin https://github.com/YOUR_USERNAME/auriren-prototype.git
git push -u origin main
```

When prompted for username, enter your GitHub username. For password, **paste the PAT** (not your GitHub password).

---

## Verify

```bash
git remote -v
git log --oneline
```

Then open `https://github.com/YOUR_USERNAME/auriren-prototype` in the browser.

## GitHub Pages (optional — host the live demo)

After pushing:

1. Repo **Settings** → **Pages**
2. Source: **Deploy from a branch** → branch **`main`** → folder **`/ (root)`** → Save.
3. Wait ~30s. The site goes live at `https://YOUR_USERNAME.github.io/auriren-prototype/` (loads `index.html`). Aura Sense lives at `/sense.html`.
