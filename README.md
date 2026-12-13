# AI Business Evaluation Framework

A buildless, read-only website. The HTML, CSS, images, PDFs and CSV are ready to serve as static files. The original framework PDF documents, canvas, overview and resource inventory are bundled in `assets/`.

## Preview locally

From this directory, run `python3 -m http.server 8000` and open [http://localhost:8000/](http://localhost:8000/).

## Deploy on GitHub Pages

1. Put the contents of this folder in the root of a GitHub repository, including `.nojekyll`.
2. In the repository’s **Settings → Pages**, choose **Deploy from a branch**, then select the branch containing the site and **/ (root)**.
3. Use the Pages URL to open the overview and direct links such as `/REPOSITORY/canvas/` and `/REPOSITORY/guides/#reader`.

Each route is a physical directory with an `index.html`. Relative links support both repository subpaths and root domains. The resource inventory opens external publisher pages only when a visitor follows a link.
