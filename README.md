# Chess Federation Website Comparison

Static comparison of the WCU website against other chess federation homepages using
fixed-size desktop and mobile viewfinder screenshots.

## What ships

- `index.html` for the UI.
- `alternatives.js` for the federation list + image paths.
- `fide_federations_out/screenshots/` for the images.

## Updating images

1. Place fresh screenshots in `fide_federations_out/screenshots/`.
2. Rebuild `alternatives.js`:

```sh
python3 build_alternatives.py
```

## Publish

Commit the files above to your GitHub Pages repo (root of the repo).
