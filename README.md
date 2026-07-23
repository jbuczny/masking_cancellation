# Masking &amp; Cancellation — project website

A small, dependency-free static website that presents the **masking** and **cancellation**
effects in hierarchical (HEXACO) personality models, together with two interactive Shiny apps
that contrast a **p-value** and a **Bayesian** approach.

**Live apps**

- p-values app — https://maskingcancellation.shinyapps.io/pvalues/
- Bayesian app — https://maskingcancellation.shinyapps.io/bayesian/

## Pages

| File | Page |
|------|------|
| `docs/index.html` | Home — overview of masking &amp; cancellation |
| `docs/definitions.html` | Definitions &amp; studies — Pletzer et al. (2020), de Vries et al. (2020), and the prerequisites table |
| `docs/paper.html` | *Masking and cancellation in behavioral addiction* — placeholder for the manuscript under review |
| `docs/apps.html` | Interactive apps — from p-values to the Bayesian approach, with links and download info |

Everything lives in the `docs/` folder: four HTML pages plus `assets/style.css` and
`assets/favicon.svg`. There is **no build step** — it is plain HTML and CSS.

## References

- Pletzer, J. L., Oostrom, J. K., Bentvelzen, M., &amp; de Vries, R. E. (2020). Comparing domain- and
  facet-level relations of the HEXACO personality model with workplace deviance: A meta-analysis.
  *Personality and Individual Differences, 152*, 109539. https://doi.org/10.1016/j.paid.2019.109539
- de Vries, R. E., Pronk, J., Olthof, T., &amp; Goossens, F. A. (2020). Getting along and/or getting
  ahead: Differential HEXACO personality correlates of likeability and popularity among adolescents.
  *European Journal of Personality, 34*, 245–261. https://doi.org/10.1002/per.2243

---

## Deploying the site on GitHub Pages

This folder is already a git repository: the website is committed on the `main` branch and the
`origin` remote points at `https://github.com/jbuczny/masking_cancellation.git`. The site is
served from the **`docs/` folder** (`docs/.nojekyll` disables Jekyll processing).

```
this folder (main)  ─push─▶  GitHub repo  ─Settings ▸ Pages─▶  https://jbuczny.github.io/
  docs/*                     jbuczny/…        source: /docs        masking_cancellation/
```

### Step 1 — Authenticate to GitHub (one time)

GitHub **no longer accepts your account password** for `git push` over HTTPS. Pick one method:

**A. Personal Access Token (simplest).**
1. On GitHub: **Settings ▸ Developer settings ▸ Personal access tokens ▸ Tokens (classic) ▸
   Generate new token**. Give it the **`repo`** scope. Copy the token.
2. Push (Step 2). When prompted for **Username**, enter `jbuczny`; for **Password**, paste the
   **token** (not your account password). macOS stores it in the Keychain for next time.
3. If it still says `403`, clear a stale saved credential first:
   ```bash
   printf "protocol=https\nhost=github.com\n\n" | git credential-osxkeychain erase
   ```

**B. SSH (no tokens after setup).**
```bash
ssh-keygen -t ed25519 -C "jbuczny@gmail.com"      # press Enter for defaults
pbcopy < ~/.ssh/id_ed25519.pub                     # copies the PUBLIC key
# On GitHub: Settings ▸ SSH and GPG keys ▸ New SSH key ▸ paste ▸ save
git remote set-url origin git@github.com:jbuczny/masking_cancellation.git
```

### Step 2 — Push

```bash
cd ~/Desktop/masking_cancellation
git push -u origin main
```

### Step 3 — Turn on GitHub Pages

1. On GitHub, open **`jbuczny/masking_cancellation`**.
2. **Settings ▸ Pages** (left sidebar).
3. **Build and deployment ▸ Source:** choose **“Deploy from a branch.”**
4. **Branch:** `main`, **folder:** **`/docs`** → **Save**.

### Step 4 — Visit the site

After a minute or two, the site is published at:

```
https://jbuczny.github.io/masking_cancellation/
```

Every future `git push` to `main` redeploys automatically.

### Updating the site later

```bash
cd ~/Desktop/masking_cancellation
# edit files in docs/ …
git add docs
git commit -m "Update website"
git push
```

---

### No-git fallback: upload through the browser

If you would rather not deal with git authentication right now, the site is small enough to
upload by hand:

1. Go to **https://github.com/jbuczny/masking_cancellation** ▸ **Add file ▸ Upload files**.
2. Drag the **`docs`** folder from `~/Desktop/masking_cancellation/` into the page (Chrome and
   Safari preserve the folder structure), plus `README.md`.
3. Write a commit message and click **Commit changes**.
4. Then do **Step 3** above to enable Pages.

### Running the site locally

```bash
cd ~/Desktop/masking_cancellation/docs
python3 -m http.server 8000     # then open http://localhost:8000
```
