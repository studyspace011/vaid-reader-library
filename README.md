# VAID Reader — HTML Notes Library

A reader-only companion for the existing VAID project. It reuses the current VAID data files and visual language, with a separate sage/forest-green identity so it is easy to distinguish from the main VAID site.

## Install in the existing VAID repository

1. Keep the existing `data/ba.json` and `data/bsc.json` files unchanged.
2. Add this `index.html` to a separate repository/folder or use it as the entry page for the Reader project.
3. Keep `data/` beside `index.html` so the app can load `data/ba.json` and `data/bsc.json`.
4. Add your HTML note files using the folder structure below.

## HTML notes folder structure

Each paper has **one folder containing everything for that paper**. The HTML file and all its images/assets are placed directly inside that same folder. Do not create a separate `images/` folder.

```text
main-folder/
├── index.html
├── data/
│   ├── ba.json
│   └── bsc.json
├── ba/
│   ├── economics/
│   │   ├── MJC-10/
│   │   │   ├── mjc_10_eco.html
│   │   │   ├── chart-1.png
│   │   │   ├── diagram-1.webp
│   │   │   └── demand-curve.svg
│   │   ├── MJC-11/
│   │   │   ├── mjc_11_eco.html
│   │   │   ├── image-1.png
│   │   │   └── image-2.png
│   │   ├── MJC-12/
│   │   ├── MIC-7/
│   │   └── MIC-8/
│   ├── history/
│   └── political-science/
└── bsc/
    ├── mathematics/
    ├── physics/
    └── chemistry/
```

Department folders are generated from the department name in JSON: `Economics` becomes `economics`, `Political Science` becomes `political-science`, and `History` becomes `history`. Paper folders retain the paper code (`MJC-10`). By default, the HTML filename uses the paper code with underscores plus a three-letter department code: `MJC-10` + `Economics` becomes `mjc_10_eco.html`.

## Image paths inside a note

Because the images sit beside the HTML file, reference them by filename only (or with `./`):

```html
<img src="chart-1.png" alt="Demand curve">
<img src="./diagram-1.webp" alt="Economic diagram">
```

The app displays the note in an iframe at its real URL, so relative images, CSS files, fonts and other assets placed beside the HTML file resolve from the same paper folder. Keep every asset used by that paper in that folder.

## Custom HTML path (optional)

By default the app expects:

`{stream}/{department-slug}/{PAPER-CODE}/{paper-code-lowercase}.html`

For a paper that uses a different location or filename, add an optional `htmlPath` field to that paper's object in `data/ba.json` or `data/bsc.json`:

```json
{
  "id": "ba-s6-eco-mjc10",
  "sem": 6,
  "dept": "Economics",
  "type": "MJC",
  "code": "MJC-10",
  "name": "International Economics",
  "htmlPath": "ba/economics/MJC-10/mjc_10_eco.html"
}
```

The existing PDF `notes` and `syl` fields are not used by VAID Reader. You can optionally add `deptCode: "eco"` to a paper in JSON to control the three-letter filename suffix; otherwise, the first three letters of the department folder are used. An optional `htmlFile: "my-custom-name.html"` can override the default filename.

## Notes

- The app is a viewer, not an uploader or CMS. Add/update HTML files and folders in the repository, then deploy as usual.
- Saved Papers and Recently Viewed are stored in the browser's `localStorage`.
- Use GitHub Pages or a local web server. Opening `index.html` directly with `file://` may prevent the JSON files from loading because of browser security restrictions.
- The app reads both existing VAID JSON files; it does not require a new `library.json`.
