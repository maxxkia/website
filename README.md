# website

Personal resume website — plain HTML + CSS, no build step.

## Local preview

Open `index.html` directly in a browser, or serve the directory:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publishing to GitHub Pages

1. Push the changes to `main` (any commit on `main` triggers a redeploy):

   ```sh
   git push origin main
   ```

2. On GitHub, go to the repository's **Settings → Pages**.
3. Under **Build and deployment**, set:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` · `/ (root)`
4. Click **Save**. The first deploy takes about a minute.
5. The site will be available at <https://maxxkia.github.io/website/>.

The repository includes a `.nojekyll` file so GitHub Pages serves the files
as-is without running them through Jekyll.
