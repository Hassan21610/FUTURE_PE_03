# Carrefour Hypermarket Landing Page

Static homepage for Carrefour Hypermarket in Sharjah, built as a single `index.html` file and ready for GitHub Pages.

## Run locally

Open `index.html` directly in a browser, or run:

```powershell
start index.html
```

## Publish to GitHub Pages

1. Create a new GitHub repository.
2. Upload the contents of this folder.
3. Push to the `main` branch.
4. In GitHub, open `Settings` -> `Pages`.
5. Under `Build and deployment`, choose `GitHub Actions`.
6. Wait for the workflow to finish.

Your site link will be:

```text
https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY_NAME/
```

If your repository is named `YOUR_GITHUB_USERNAME.github.io`, the site link will be:

```text
https://YOUR_GITHUB_USERNAME.github.io/
```

## Files

- `index.html`: main landing page
- `.nojekyll`: disables Jekyll processing on GitHub Pages
- `.github/workflows/pages.yml`: deploys the site to GitHub Pages
