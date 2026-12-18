# GitHub Setup — Lumière Beauty Studio

Step-by-step instructions to put this website on GitHub and publish it with GitHub Pages.

---

## 1. Create the repository on GitHub

1. Sign in at <https://github.com>.
2. Click the **+** button (top right) → **New repository**.
3. **Repository name:** e.g. `beauty-salon-website`.
4. **Visibility:** Public (required for free GitHub Pages) or Private.
5. **Important:** Do **not** tick "Add a README", ".gitignore" or "license" — you already have files locally and an empty repo avoids merge conflicts.
6. Click **Create repository**.
7. Copy the repository URL shown on the next page. It looks like:
   - HTTPS: `https://github.com/<your-username>/beauty-salon-website.git`
   - SSH: `git@github.com:<your-username>/beauty-salon-website.git`

---

## 2. Push the code from your computer

Open a terminal (or Git Bash on Windows) and run these commands from **inside the `beauty-salon-website` folder**:

```bash
# 1. Go to the project folder (adjust the path to where you saved it)
cd /path/to/beauty-salon-website

# 2. Initialise a git repository
git init

# 3. Stage all files
git add .

# 4. Make your first commit
git commit -m "Initial commit: Lumière Beauty Studio website"

# 5. Rename the default branch to main
git branch -M main

# 6. Connect to your GitHub repository (replace with YOUR URL)
git remote add origin https://github.com/<your-username>/beauty-salon-website.git

# 7. Push the code to GitHub
git push -u origin main
```

> **First-time Git setup?** If Git asks who you are, run once:
> ```bash
> git config --global user.name "Your Name"
> git config --global user.email "you@example.com"
> ```
> When prompted for a password on HTTPS, use a **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens, with *Contents: Read and write*), not your account password. Alternatively use SSH (`git remote add origin git@github.com:<user>/<repo>.git`) with an SSH key added to GitHub.

### If the repository already has a README/commit

If you created the repo with a README, pull first and then push:

```bash
git pull --rebase origin main
git push -u origin main
```

### If `origin` already exists

```bash
git remote set-url origin https://github.com/<your-username>/beauty-salon-website.git
```

---

## 3. Verify the push

Refresh the repository page on GitHub. You should see:

```
index.html
README.md
GITHUB_SETUP.md
css/
js/
assets/
```

---

## 4. Enable GitHub Pages (optional — to publish the site)

1. In your repository, click **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Click **Save**.
5. Wait 1–2 minutes, then refresh the page. GitHub shows:

   **Your site is live at** `https://<your-username>.github.io/beauty-salon-website/`

6. Open that URL to check the live site. Every future push to `main` updates it automatically within a minute or two.

> No build step or GitHub Actions workflow is needed — this is a pure static site.

---

## 5. Making changes later

After editing any file (prices in `js/main.js`, text in `index.html`, styles in `css/styles.css`):

```bash
git add .
git commit -m "Update prices and salon details"
git push
```

---

## 6. Quick troubleshooting

| Problem | Fix |
|---|---|
| `remote origin already exists` | `git remote set-url origin <your-repo-url>` |
| `failed to push some refs` / rejected | `git pull --rebase origin main` then `git push -u origin main` |
| Authentication failed on HTTPS | Use a Personal Access Token as the password, or switch to SSH |
| Pages URL shows 404 | Wait 2–3 minutes; confirm branch is `main` and folder is `/ (root)`; make sure `index.html` is in the repo root |
| Images missing on Pages | Confirm the `assets/` folder was committed (`git status`, then `git add assets` and commit) |
