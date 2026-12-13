# AI Business Evaluation Framework

A buildless, read-only website. The HTML, CSS, images, PDFs and CSV are ready to serve as static files. The original framework PDF documents, canvas, overview and resource inventory are bundled in `assets/`.

## Preview locally

From this directory, run `python3 -m http.server 8000` and open [http://localhost:8000/](http://localhost:8000/).

## Publish with GitHub Pages

1. Push the site to the `main` branch of a GitHub repository. If starting from the ZIP, extract its contents to the repository root. Keep `.github/workflows/pages.yml`, `.nojekyll`, and `index.html` in their original locations.
2. In GitHub, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. For the first deployment, open **Actions → Deploy to GitHub Pages**, select **Run workflow**, and choose `main`. Open the Pages URL shown in the deployment after it succeeds.

Future pushes to `main` trigger deployment automatically. The workflow stages the static pages and assets in a temporary directory before uploading them to Pages.

Each route is a physical directory with an `index.html`. Relative links support both repository subpaths and root domains, including links such as `/REPOSITORY/guides/index.html#reader`. The resource inventory opens external publisher pages only when a visitor follows a link.
