# Grayling Group website prototype

Static prototype. Open `index.html` in a browser, or host the folder on GitHub Pages
(Settings > Pages > Deploy from branch > main / root).

## Publish to GitHub Pages

1. Open the repository:
   [Srividhya-uk/Grayling-Group-Prototype](https://github.com/Srividhya-uk/Grayling-Group-Prototype).
2. Upload this folder's contents to the repository: `index.html`, `assets/`,
   `README.md` and `.nojekyll`. Keep `index.html` at the repository root.
3. In **Settings > Pages**, choose **Deploy from a branch**, select **main** and
   **/(root)**, then **Save**.
4. Use the published website URL shown on the Pages settings screen. The expected
   address is <https://srividhya-uk.github.io/Grayling-Group-Prototype/>.

For browser uploads, GitHub allows up to 100 files per upload. The separate browser
upload package divides the site into `01-upload-first` and `02-upload-second`.
Upload the *contents* of each folder to the same repository root in two commits;
keep the `assets/` folder structure. Do not upload the ZIP file itself or either
numbered wrapper folder. `.nojekyll` is a hidden file; the plain HTML site also
works if the browser upload omits it.

GitHub documentation:
[Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site),
[Browser uploads](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## Files

- `index.html` – the whole site (pages use hash links, e.g. `#region-uk`)
- `assets/images/` – photos, client logos, case study and office images
- `assets/fonts/` – web fonts (if any)

Keep the `assets` folder next to `index.html`.

Missing portraits use four local, AI-generated dummy headshots. These are fictional
people, not photographs of the named employees. The prompts and asset list are in
`assets/images/dummy-headshots.json`. Available staff photographs are retained.
Existing office banners are also bundled locally; their original URLs are recorded
in `assets/images/office-banner-sources.json`.

News and work listings share Sector and Expertise filters, combined with their
existing category tabs. News retains its search field and visible result count;
work omits the search field and keeps its count available to screen readers.
The prototype classifications are held in
`CONTENT_FACETS` in `index.html` so they can be replaced with approved CMS metadata.

Static photo areas, page introductions, article sections and call-to-action bands
use gentle scroll parallax. Existing reveal and showcase animations are retained.
Movement is smaller on mobile and disabled for reduced-motion preferences.

Validation: five parallax behavior checks and seven existing interaction checks
passed. All 94 routes retain their original content and layout markup; existing
CSS and animation handlers are unchanged. Rendered browser checks were unavailable.
