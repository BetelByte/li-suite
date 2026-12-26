# Sluushi’s Li-Suite

Static field guide for **Li-Prompt (Modular v5)** and the optional **Li-Tracker 0.3.1** extension. The site has no build step, JavaScript, analytics, fonts from a CDN, or sign-in. Opening the page does not contact a model or image provider.

## Files

- `index.html` — kit overview, separate installation instructions, a [preset changelog](https://betelbyte.github.io/li-suite/#preset-changelog), scan costs, optional image settings, and captioned interface gallery.
- `guide.css` — local, responsive stylesheet.
- `assets/` — supplied Li-Suite cover, Sluushi icon, and 3 original screenshots. Gallery enlarge links open the original images.
- `downloads/li-prompt-modular-v5.json` — the ready-to-import preset. The v5 download keeps its URL-safe filename across preset patches.
- `.nojekyll` — serve the files as supplied from the publishing branch.

The extension is **not** bundled. Its install source is <https://github.com/BetelByte/li-tracker> on `main`. Lumiverse 1.3.0 or later is required for the extension. The preset does not require the extension.

## Preview under a project path

From the directory **above a clean checkout**, run `python3 -m http.server 8000 --bind 127.0.0.1`. Open `http://127.0.0.1:8000/<checkout-name>/`, replacing `<checkout-name>` with the checkout directory name. Use only a local test directory for this preview. Stop the server with Ctrl+C.

## Publish with GitHub Pages

1. Place this project at the root of the intended website repository on `main`. Do not add it to the extension repository.
2. In the website repository, open **Settings → Pages → Build and deployment**.
3. Set **Source** to **Deploy from a branch**. Select **main** and **/(root)**, then save.
4. After the Pages deployment finishes, open the URL in **Settings → Pages**. Check both hero links. Download the preset and open each gallery original. No custom domain or workflow file is required.

## Maintain the guide

Keep stylesheet, image, and download URLs relative to the project root (for this one-page site, no leading `/`). Keep the repository link absolute. Review version numbers, menu labels, permissions, scan costs, and image defaults against the extension release README when updating. Keep all extension source, archives, local configuration, and unrelated media out of this project.

Copy a new supplied preset as bytes; do not reformat or regenerate it. Update both download links, the version labels, and this checksum together. To validate the current download:

```sh
python3 -m json.tool downloads/li-prompt-modular-v5.json > /dev/null
sha256sum downloads/li-prompt-modular-v5.json
```

Expected SHA-256 for the v5 Scene Thread patch (65,777 bytes):

```text
2fed424ebe80e9052339c7515f1204e55ae3918e453203679cd3fdb9dd172be8
```

After an edit, test keyboard access to the skip link, navigation, setup disclosures, and gallery links. Check that the entire cover is visible and the page does not scroll horizontally on phones.
